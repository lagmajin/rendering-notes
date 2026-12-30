# GPU で光源候補や経路キューを共有すると何が減る？

[直接照明のリザーバ](reservoir-di.md)で画素ごとに K 個の候補を比較する。候補の生成、受光点ごとの評価、選ばれた経路の追跡を分けて数えると、共有が効く範囲を見積もれる。

## 候補生成を減らすと画面の粒はどう変わるか

32 レーンが全て有効で K = 4 とする。受光点に依存しない同一分布から各レーンが独立に光源上の点を 1 個生成し、自分と別の 3 レーンからそれぞれ 1 個ずつ読む。生成は 128 回から 32 回へ 75% 減る。受光点と光源点の組の評価は 128 回のまま。距離、余弦、面積から立体角への PDF 変換、BSDF、MIS は受光点で変わる。最後に 1 本ずつ影を調べるならそれも 32 本のまま。

受光点で枝の確率が変わるライトツリーにこの計算はそのまま使えない。共有元の提案分布と支持域を確認する。また [WaveReadLaneAt](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/wavereadlaneat) は非アクティブなレーンの値を保証しない。[WaveActiveBallot](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/waveballot) で読み元を確認し、無効なら自分を読んで独立に再生成する。分岐が多いほど節約は小さくなる。

落とし穴は同じ 4 レーンで候補一式を回す場合。各画素の分散が同じでも、誤差が一緒に動けば局所平均が揺れる。各画素の誤差分散を σ²、異なる画素間の平均相関を ρ とすると、共分散を足して

    Var(画素 n 個の平均) = σ² [1 + (n − 1)ρ] / n

となる。仮に 4×4 画素で ρ = 0.1 なら、独立な場合に比べ分散は 2.5 倍、標準偏差は約 1.58 倍。レーン番号の上位ビットも入れ替えて共有先を散らす方法が考えられるが、番号と画面上の距離の対応は保証されない。静止画の乱数だけを変え、各画素と局所平均の時間標準偏差を両方調べる。ブロック境界の影響は平均窓の位置をずらして確認できる。

## 互いに排他的な経路だけが容量を共有できる

最初の散乱で拡散か光沢の一方へ最大 1 本だけ進むとする。入力 N 本なら両キュー長の和は N 以下。同じ配列の先頭と末尾から詰めれば、各 N 枠を予約する方式の半分で足りる。512×256 画素、4 spp、1 件 64 バイトなら、本体だけで 64 MiB から 32 MiB。64 行ずつ完結させれば 8 MiB まで下がるが、4 回に分けて同期と合成が必要になる。面光源と環境光へ同時に影を飛ばす場合は合計 2N 本になり得る。

[WavePrefixCountBits](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/waveprefixcountbytes) で同じキューへ書くレーンに連番を振れば、そのグループのカウンター更新は 1 回。容量を超えた仕事を捨てると光が失われるので、その場で追跡するなどの退避先を用意する。

以上は理論回数と容量の試算。経路状態の書き戻しと再読込、同期、空きスロット、合成の時間まで GPU タイムスタンプに含める。短い経路が多いと分類の費用を取り返せない可能性がある。処理の分割については [pbrt 第4版の Wavefront 実装](https://pbr-book.org/4ed/Wavefront_Rendering_on_GPUs/Path_Tracer_Implementation)、標本平均については[サンプリング](sampling.md)も参照。

## 保存を計測区間から外せば、連続描画と同じ時間になるか

描画の前後で GPU タイムスタンプを打っても、次の描画までの空き時間は試行ごとに違う。画像の転送と保存を毎回待つと、負荷の変化や他の処理の影響を受ける可能性がある。時刻だけからクロック変動などの原因までは特定できない。

比較方法の一つは、画質評価用に画像を保存した後、同じフレーム列を画像の読み戻しなしで再描画し、両方の中央値と上位分位点を残すこと。カメラ、時刻、乱数、予熱、初期履歴を揃える。適応サンプリングが前フレームに依存する場合、途中の 1 枚だけを繰り返すと選ばれる仕事量まで変わる。

例えば 1920×1080 の RGBA 32 ビット浮動小数点画像を 12 枚転送する場合、転送する画像本体は 1920×1080×16×12 = 398,131,200 バイト（約 380 MiB）。時間だけを測る再描画ではこの画像転送は 0 バイトで済む。タイムスタンプ取得と同期は残り、撮影分と合わせると描画回数は倍になる。映像出力そのものの高速化率を知るには、別に保存まで含めた経過時間が必要になる。

## 自動でキューを選ぶ費用は何枚で回収できるか

### 帯の高さを決める

1 枚を複数の帯に分割するなら、収まる最大行数ちょうどで切る必要はない。高さ H に対してメモリに収まる上限を L 行とすると、最小帯数は B = ceil(H / L)。各帯の上限を ceil(H / B) 行まで縮めても帯数は増えない。

仮に 1,000 行の画像で上限 400 行なら、400、400、200 の 3 帯を 334、334、332 にできる。作業領域の行数は 400 から 334 へ 16.5% 減り、描画回数は同じ。各行の経路数や長さが違うので、これが最速とは限らない。タイルの境界と揃える必要があれば、行をタイル単位に換算して切り上げる。

### 試走と本番を分ける

初期費用の増分を C、基準と選択後の 1 枚あたりの時間をそれぞれ t₀、t₁ とする。時間が直列に足せる仮定で、N 枚の正味の短縮は

    N × (t₀ − t₁) − C

となる。例として t₀ = 12 ms、t₁ = 10 ms、C = 6 秒なら、描画だけで 16.7% 短縮しても 3,000 枚でようやく同じ時間。240 枚なら 480 ms の節約に 6 秒を使う。仮に保存済みの判定を再利用して C が 80 ms に下がれば、同じ 240 枚で 400 ms を節約できる。これらは算術例。コンパイルを本番でも行う場合は両方式の差額を使う。CPU と GPU の処理が重なる場合は GPU 時間の差だけから総時間を予測できない。

試走では基準を最初と最後に置き、同じ乱数と履歴条件で各フレームを照合する。中央値に加えて遅い側の分位点と勝ったフレームの割合を記録する。候補を多数試すほど偶然速かったものを選びやすいので、選択後に別の乱数で順序を反転して検証する。試走だけで時間を使い切る短い確認用レンダーには、保存済みの設定がなければ基準で描く方法もある。

光源候補の共有は画素間の相関を変える。速度だけを目的にキューを選ぶときは共有の有無を固定する。保存した判定を再利用する際もシーン、解像度、サンプル数、メモリ上限、シェーダー、GPU とドライバーなどの変更を区別する。カメラが移動して経路の構成が変わる場合は、代表区間の取り直しが必要になる。

## 同じ画素の標本を複数スレッドに分けると何が減るか

1画素12標本の平均を考える。1スレッドで順に描く代わりに、3スレッドが標本番号を3で割った余りで分担すると、各スレッドの直列ループは12回から4回に減る。一次レイは合計12本のままで、理想化した等コストの標本処理の直列部分だけが約67%短くなる。

32画素を1グループとし、各スレッドが自分の部分和を FP32 の4成分で保存する例では、共有メモリが 32×3×16 = 1536 バイト必要になる。さらに全員の同期と画素ごとに2回のベクトル加算が必要。画面が大きく元から十分な並列性がある場合、これらの追加費用が勝ちやすい。どの解像度で逆転するかは GPU 実測が必要になる。

比較時には乱数を画素・標本番号・反射深度・用途から引く。前の経路が消費した乱数の個数に依存すると並列化で標本自体が変わる。各画素の経路数が同じでも FP32 の和の順序で下位ビットが変わるため、レイ本数と画素の最大絶対差を別々に確認したい。

関連：[深い反射だけ標本数を半分にできるか](sampling.md#深い反射だけ標本数を半分にできるか)

## 影レイを画素ごとにまとめると何枠余るか

幅 8 の SIMD で、隣り合う 4 画素から影レイがそれぞれ 9、7、9、7 本出たとする。画素ごとに処理を終えると必要な呼び出しは 2 + 1 + 2 + 1 = 6 回。48 枠のうち 16 枠が空く。画素境界をまたいで順番に詰めれば 4 回で済み、呼び出しは 3 分の 1 減る。どちらも判定する影は 32 本で、これは呼び出し回数の試算。

一般に幅 W、画素ごとの本数 nᵢ なら、前者は Σᵢ ceil(nᵢ / W)、後者は ceil(Σᵢ nᵢ / W)。全画素が W の倍数なら差はない。画素をまたぐ方式では寄与の戻し先が必要で、32 ビットの画素番号を 8 枠に持たせれば追加で 32 バイト。受光点や光源が散らばると、同時にたどる BVH の枝が増えることもある。

実装を比較するなら、一次・間接・影を分け、同じレイ列の再生と画素への加算を含む描画全体の両方を測る。可視性が後続の経路選択に影響する場合は判定を先送りできない。独立な直接照明項でも、加算順が変われば有限精度で端数が変わり得る。

### row queue では端数fallbackの機会が減る

画素ごとのpacketは各画素の末尾で幅未満になりやすい。画素をまたぐrow queueはその端数を後続画素で埋められるため、rowの終端に残るtailだけをscalarへ戻しても対象数が小さくなる。Core i5-13600KF、MSVC Release、64²・8 spp・深度6・単一worker、幅8、36灯と224×224セルの三角形床、6 seed・各11 resident回で、row packet8とtail閾値4/8を比較した。中央値のscalar復帰は閾値4で36/41レイ、閾値8で176/206レイで、影レイ全体のそれぞれ約0.08/0.09%と0.38/0.44%。全画像はrow packet基準と一致した。

基準時間 / fallback時間のseed比中央値は、36灯で閾値4が1.004（4/6 seedで速い）、閾値8が0.987（3/6）、床で1.009（3/6）と0.995（3/6）。seedの5–95%範囲は0.80前後から1.20台まで広く、測定揺らぎを越える改善は確認できない。tailが少ないという機構上の予想は支持するが、row queueでscalar復帰が速いとは結論できず、採用根拠もない。[条件・seed別測定](https://github.com/lagmajin/raytracing-research/blob/main/docs/measurements/embree/shadow-row-fallback.json)

## CPU のパケットと GPU のキューは同じ最適化ではない

Embree は 1・4・8・16 本のレイ問い合わせを用意し、シーンに coherent / incoherent の最適化ヒントを渡せる。これは「SIMD 幅を埋めれば常に速い」という約束ではなく、レイの近さや走査の性質を実装に伝える仕組みである。OSPRay は Embree を加速構造の基盤に使い、CPU側のカーネルを ISPC で SSE4・AVX・AVX2・AVX-512・NEON へ展開し、tasking と組み合わせる。レイの束ね方、命令幅、スレッド分配を一緒に設計している。

GPU の pbrt-v4 WavefrontPathIntegrator は別の問題を扱う。反射や交差など同じ種類の仕事をキューに分け、GPU 上で多数の経路をまとめて処理する。pbrt の解説では、実装がアルゴリズムを変えずにメモリ配置と並列化を扱う一方、同じ wavefront 方式は CPU では通常不利とされる。したがって CPU の SIMD パケットを GPU キューへそのまま移すのではなく、CPU ではレイのまとまりと命令幅、GPU では分岐発散・占有率・キュー転送量を別々に測る必要がある。

手元の Windows x64 / Core i7-13700KF の同一レイ再生では、900 球シーンの Embree 8-wide は独自 BVH8 と比べて一次 coherent で 1.36 倍、間接 incoherent で 1.31 倍、影 incoherent で 1.41 倍だった。同じ間接レイを coherent ヒントで渡すと 0.72 倍、影を coherent とすると 0.92 倍だった。ここでの比はパケット詰め替えと結果書き戻しを含む再生計測で、描画全体の速度比ではない。近接する一次レイと散らばりやすい後続レイを同じ扱いにしない価値は示すが、他の CPU やシーンにその倍率を外挿できない。[測定条件と全シーン](https://github.com/lagmajin/raytracing-research/blob/main/docs/embree.md#4%E6%9C%AC%E3%83%BB8%E6%9C%AC%E3%82%92%E3%81%BE%E3%81%A8%E3%82%81%E3%82%8B%E3%81%A8%E3%81%A9%E3%81%AE%E3%83%AC%E3%82%A4%E3%81%AB%E5%8A%B9%E3%81%8F%E3%81%8B)

同じ判断を描画全体で確かめるため、Core i5-13600KF / MSVC Release、64²・8 spp・深度6、primary packet8、36灯と224×224セル三角形床、6 seed・各11 resident回で影packetのhintを比較した。基準はpixel単位のincoherent packet。基準時間 / 方式時間の中央値は、pixel coherentで0.942 / 0.892、row coherentで0.935 / 0.869（36灯 / 床）。row incoherentは1.025 / 1.010。全画像は一致したがseed比5–95%範囲はすべて1をまたぎ、coherentの安定した回帰とも改善とも断定できない。行をまたいで近接pixelのrayを集めてもcoherent hintの利得は現れなかった。この条件では既定のincoherentを維持する。[測定条件と全標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/measurements/embree/shadow-coherence.json)

GPU の最初の段階分割として、512² の一次レイ生成と交差・normal/roughness 出力を2 dispatchに分けた。RTX 4070 Ti の3シーン×3 seed、各31回のresident dispatchで、inline probe比の速度中央値は 0.434 倍（分割版は2.30倍の時間）。PFM全成分は9組で一致した。分割版は32 byte/レイ、合計8 MiBのバッファと UAV barrier を追加し、この単純な固定レイ workload では速くならなかった。経路長や材質が混在する完全な wavefront path tracing の効果を測った結果ではない。[条件と全標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/wavefront-primary.md)

次にhitだけを密なqueueへ詰め、3段目のconsumerがAOVを元の画素へscatterする構成を測った。recordはpixel IDとAOV 4値を20 byteで保持する。512²ではworst-case queueに5 MiBを確保する。RTX 4070 Ti、同じ3 scene × 3 seed、各31 resident timestamp標本では、inline / 2段 / compact 3段のdispatch中央値が Cornell 0.03379 / 0.07782 / 0.06861 ms、many_lights 0.03072 / 0.07680 / 0.06656 ms、specular 0.03584 / 0.07987 / 0.06963 msだった。PFM全成分は9組すべてで一致した。many_lightsでは220,310/262,144（84.0%）がhitで、missをqueueから省いたが、scatterと追加dispatchを回収できず、3段版はinlineの約2.03倍の時間だった。consumer dispatchは最大画素数分launchしてqueue count以降をguardで抜けるため、indirect dispatchの節約はまだ測っていない。これらの値は一次AOVだけのGPU timestampで、path tracing全体には外挿しない。[条件と全標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/wavefront-primary.md)

mirrorだけでなくdiffuse一次hitも二次ray queueへcompactした。mirrorは反射方向、diffuseは `hash(pixel ^ hash(seed))` から作るcosine方向を使い、inline `--probe 8` と同じ決定的bounceを比較。二次レイは t ≤ 2e-5 を自己交差としてhit距離に数えない。RTX 4070 Ti、512²、3 scene × 3 seed、各31 resident timestamp標本で、queue countはCornell 257,944、many_lights 203,644、specular 232,293。queueは28 byte/slot、worst-case 7 MiB。inline / wavefront dispatch中央値は Cornell 0.06861 / 0.10547 ms、many_lights 0.05402 / 0.08870 ms、specular 0.06758 / 0.10547 msで、速度比中央値0.641（wavefrontが約1.56倍の時間）。一次の連続AOV差は最大1.91e-6。secondary hit/miss分類は全2,359,296件中21件だけ異なり（8.90e-6）、同じhitだった二次距離の最大差は5.70e-4。小さな有限精度差で接線近くの交差分類が変わるので分類差と距離差は分けて記録する。これは一回の決定的bounce hit probeであり、throughput、radiance推定、ガラス・rough散乱や次bounce以降は未実装。[実装と全標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/wavefront-primary.md)

次はthroughputと乱数状態をqueueへ持ち、二次散乱の寄与まで含む画素誤差と全dispatch費用を比較する。GPUのキュー方式は速度に加え、キュー容量、空き枠、同期、メモリ往復を記録する。パケット幅やキュー方式の採用は、理論上のレーン数で決めず実機の処理全体で決める。

CPUの4-ray AVX2 binary-BVH traversalでも、stackが残るray laneが3未満になったら残りをscalar traversalへ渡すfallbackを調べた。Core i5-13600KF、3 scene×camera/random、各30 process pairでは、threshold 3 / scalar binaryの時間比中央値がCornell random 0.914 [paired-bootstrap 95%: 0.895–0.943]、36灯 random 0.996 [0.984–1.018]、terrain random 0.939 [0.929–0.963]。random rayのlane不足が大きいsceneでは一部のscalar binary処理を置き換える価値があったが、threshold 2はCornell randomで1.028、threshold 4はterrain randomでthreshold 3より遅く、固定値は安定しない。cameraはfallbackの無い束もあり、切替判定の存在自体も処理費になる。全条件で既存BVH8が速く、threshold 3でもfallback/BVH8は中央値1.285〜1.806。laneが減った後のscalar退避はbinary packetの局所改善であり、BVH8に代わる一般最適化とは言えない。[全条件と再現コード](https://github.com/lagmajin/raytracing-research/blob/main/docs/bvh-ray-packet.md#生存-lane-が減ったら-scalar-traversal-へ切り替える)

AVX2箱判定でrayごとの逆方向を計算して除算を乗算へ置き換える案を修正したmask kernelで再測定した。前版には32-byte SIMD storeを16-byte `int[4]`へ書く配列幅不整合があったため、格納先を`int64_t[4]`へ直し、3 scene×camera/random、各30 process pairを取り直した。Core i7-13700KF / Clang 22.1.3 Release。inverse packet/divide packet比中央値はCornell 1.583/1.611、36灯1.428/1.202、terrain 1.068/1.030。全6条件のprocess bootstrap 95%区間は1を上回り、逆数packetが3〜61%遅い。BVH8内のinverse/divide比は1.015/1.015、0.997/0.999、1.003/1.001で各区間が1を含み、差は未確定。修正版は全rayでhit ID・距離・normalが一致した。AVX2除算を外してもnodeごとの6積と保守幅の費用が残り、演算数だけでは速度を予測できない。[条件と全標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/bvh-ray-packet.md#レイ逆数の先計算はray-packetで得か)

固定4-ray packetでstackが尽きたlaneへ次のrayを補充すると、random streamのlane fillは58.7〜81.6%から約100%へ上がった。固定packetに対する時間比中央値はCornell 0.861 [95%: 0.846–0.874]、36灯0.949 [0.930–0.973]、terrain0.804 [0.797–0.819]。一方cameraはCornell 0.961、terrain0.925まで短縮したが、36灯は1.013 [0.997–1.032]で差を判別できない。rayの進む組が変わることでcache/localityなどlane fill以外も変化するため、fillの上昇だけを速度に読み替えない。refillでもBVH8より1.33〜1.85倍の時間を要し、低稼働laneを使い切る方法の利点はbinary packet内に限られた。[条件と全標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/bvh-ray-packet.md#traversal終了laneへstreamの次rayを補充する)

any-hitでは遮蔽がわかったlaneのstackを捨てて、次rayへ即時refillする。random originからのfinite segment 8192本、Core i5-13600KF、3 scene×30 process pairで、遮蔽率はCornell 29.8%、36灯/terrain 52.6%。fixed/refill lane fillは56.8/100%、63.5/100%、57.9/100%。refill/fixed時間比中央値は0.746 [95%: 0.741–0.755]、0.740 [0.733–0.744]、0.717 [0.713–0.733]。BVH8比はCornell 0.949 [0.943–0.961]と約5%短いが、36灯1.186、terrain1.134と遅い。これは面上からlightへ向かう実shadow ray streamではないため、Cornellの逆転は限定したany-hit分布に限る。[条件と全標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/bvh-ray-packet.md#traversal終了laneへstreamの次rayを補充する)

実際に`trace`が作るshadow streamを2 spp・depth6・power light selectionで6 seeds captureし、3 sceneそれぞれ60 process pairで再生した。blocked率はCornell/36灯/terrainでseed間8.0–8.4/8.4–9.1/8.6–8.9%、fixed packet fill中央値は97.2/74.7/58.5%。refill/fixed時間比のseed階層bootstrap中央値は1.097 [95%: 1.095–1.128]、0.956 [0.947–0.967]、0.769 [0.761–0.785]。つまり低lane fillの36灯とterrainでは約4%・23%短縮したが、fillの高いCornellは約10%遅く、seed別でも同方向だった。refill/BVH8は1.677 [1.669–1.712]、1.973 [1.948–1.980]、1.674 [1.652–1.699]で全scene遅い。空きlaneを埋めるとbinary packet内では計測時間を減らせる場合がある一方、BVH8の比較優位を覆さない。これはcapture ray replayのintersection loopで、full renderの速度比ではない。[capture条件と全標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/bvh-ray-packet.md#path-tracingからcaptureした実shadow-stream)

2025年のAxis-Normalized Ray-Box Intersectionは、方向の最大絶対成分を1に変換してその軸のslab計算を消し、残る2軸を検査する。ray変換を一度にして複数boxで使う方式を、Cornell BVHの固定node-box replay（16,384 rays、1 rayあたり32 box、524,288 pair）で既存3軸`Box::hit`と比べた。Core i7-13700KF、Clang 22.1.3 Release、30 process。scalar、正規化、AVX2 divide packet、AVX2 reciprocal packetのhit maskは全pairで一致した。正規化/既存divideの時間比中央値は1.289（1.0に対し28.9%遅い、process範囲1.246–1.333）。正規化rayの作成時間も含め、作成したrayを32 boxへ再利用した。AVX2 divide/scalar比は0.412、reciprocal/divide比は1.033で、逆数作成・gather費込みではreciprocalが約3.3%遅い。軸平行、接線上、ゼロ方向、subnormal方向のroot box fixtureも一致した。この条件ではray単位の正規化費をbox間で償却しても速くならなかった。変換と追加clip、CPUの除算性能、コンパイラの生成コードが式上の除算削減を相殺しうる。これはisolated box kernelで、pair grouping費とBVH traversalは含まない。[方法・全標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/bvh-ray-packet.md#axis-normalized-ray-box-intersection固定box-replay)・[原論文](https://diglib.eg.org/items/b419b5a1-74b0-467d-8302-ea6878cb6f9d)

DXRのD3D12 API traceとGPU command-list activityも別の測定層として読む。Nsight Systems single captureではDispatch API 15 callsのCPU区間合計が0.0576 ms、GPU workloadは非ゼロ14件で中央値2.177 msだった。同じcapture内にAS build API 3 calls・CPU合計0.1390 ms、prebuild-info API 3 calls・CPU合計39.52 msも記録された。これらのAPI区間をGPU時間へ足さず、GPU workloadもPIX markerがなければAS build・trace・readback別の時間と解釈しない。profileにはRT shaderのlane activity・cache throughput・spill countersがなく、shader bottleneckの断定には別のNsight Graphics captureが要る。[capture条件と制約](https://github.com/lagmajin/raytracing-research/blob/main/docs/dxr-shadow-stage-ablation.md#nsight-systems-のdx12-command-list-trace)

光源幾何のキャッシュが増えたlight working setで得かを、36個の面光源を同じ総面積の小面へ分割して確認した。i7-13700KF / Clang 20.1.8 Release、64²・4 spp・深さ5、8 seeds×3 process pair、各process内7 resident draw。36/144/576灯で base/cache時間比は1.006 [階層bootstrap中央値95%: 0.937–1.449]、1.010 [0.795–1.471]、0.995 [0.770–1.059]。全ての区間が1を含み、576灯でも差はほぼない。各pairのPFMとray/BVH countersは一致。cacheは光源1個につき32 Bで、576灯では18,432 Bを追加する。光源数を増やすことは一回のNEEが参照する光源幾何のworking setを広げるが、キャッシュによる安定した描画短縮は示さなかった。[比較条件・全標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/limits.md#同じ発光面積を36-144-576灯へ分割)

DXRのshadow stageは通常のGPU timestampだけでは交差、any-hit、後段shadeを直接分離できないので、shadow traversalをcompile-timeで外し全shadowをvisibleにする診断ablationを使った。RTX 4070 Ti、DXR 1.1 inline、Cornell/36灯×64²/256²/512²、32 spp・深さ6、5 seeds×11 resident timestampで、ablation/static-no-stats dispatch比は0.720–0.743。shadow stageと周辺制御をなくす上限推定として約26–28%短いが、交差命令単独の費用ではなく、無遮蔽を仮定するため非物理な出力差もある。shader/分岐/occupancyが変わるので、この短縮を不偏な最適化の予測値としない。dynamic/static no-statsのPFMは全条件で一致した。Nsight countersがない場合でもtimestamp A/Bから上限を得られる一方、内部の命令やspillの説明は未確定のままにする。[条件・全標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/dxr-shadow-stage-ablation.md#rtx-4070-ti-での再測定)

参考資料:
- [Embree API: packet interfaces と coherent / incoherent flags](https://github.com/RenderKit/embree)・[ライセンス](https://github.com/RenderKit/embree/blob/master/LICENSE.txt)
- [OSPRay README: ISPC、Embree、tasking と対応 ISA](https://github.com/RenderKit/ospray)・[ライセンス](https://github.com/RenderKit/ospray/blob/master/LICENSE.txt)
- [pbrt 4e, Wavefront Rendering on GPUs](https://pbr-book.org/4ed/Wavefront_Rendering_on_GPUs)
- [pbrt-v4 ソースとライセンス](https://github.com/mmp/pbrt-v4)

Embree、OSPRay、pbrt-v4 のソースは各リポジトリで Apache-2.0 と明記されている。ここでは実装コードの転記をせず、公開された設計説明と API の考え方を参照した。依存を追加する場合は、各リポジトリのライセンスに加えて同梱・推移依存のライセンスも確認する。


## throughput と RNG state を加えても、1 bounce では queue の費用を取り返せるか

queueへ pixel ID、二次rayのorigin/direction、throughput、次bounce用RNG stateを保存すると 44 B/slot になる。512²では最悪 11 MiB を確保する。RTX 4070 Ti / driver 621.47、512²、1 sample、深度2、3 scene × 3 seed、各31 resident timestamp標本で、inline `--probe 9` と3段wavefrontを比較した。probeはmirror/diffuse面から決定的なsecondary rayを1本飛ばし、終端light材質の寄与だけをRGBへ返す。直接照明、MIS、rough/glass散乱、追加bounceを含まない診断である。

Cornell / many_lights / specular の median dispatch ms は inline 0.06861 / 0.05632 / 0.06861、wavefront 0.11469 / 0.09216 / 0.11469。9組の inline/wavefront 比中央値は 0.598、すなわちこの workload では wavefront が約1.67倍の時間だった。queue countは257,944 / 203,644 / 232,293。RGBとsecondary hit maskは全9組で一致し、最大絶対差・RMS差は0、distance AOVも一致した。miss約22.3%のmany_lightsでもappend、barrier、shade dispatchの費用を回収できない。保存したRNG stateは1 bounce終端のため未使用である。長い経路、重い材質、indirect dispatchや複数material queueの評価には外挿しない。[条件・再現・全標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/wavefront-primary.md)


## wave 内で queue reservation をまとめると GPU 時間も減るか

WaveActiveCountBits と WavePrefixCountBits を使えば、各生存rayが個別に atomic reservation を取る代わりに、active waveごとに1回だけ予約し、prefixでslotを配れる。512²全画素、NVIDIA 32-lane waveを仮定すると予約操作の理論最大数は262,144から16,384へ16分の1になる。ただしこれはシェーダー上の操作回数で、実機のatomic transaction数をcounterで数えた値ではない。

RTX 4070 Ti / driver 621.47、512²、3 scene × 3 seed、各31 resident標本で、inline・rayごとのatomic・wave集約atomicを比較。grouped版は全9組でRGBとsecondary hit maskが一致。atomic/groupedのGPU dispatch中央値比は9組中央値1.000で、処理時間の改善は検出できなかった。Cornell と specular のscene中央値では約0.9%短いが、many_lightsは約1.1%長く、個々のseedにも逆転があるため一貫した効果ではない。atomic回数を減らしてもqueue書込、secondary intersection、barrier、shade dispatchは残り、この条件ではそこが支配的と考えられる。wave集約は正しさを保つが、時間短縮を示さず、既定化する根拠にはならない。[実装とresident標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/measurements/wavefront-transport.json)


## queue を二回組み直して深度3へ伸ばすと費用を回収するか

一次hit後にqueue1、次のscatter後にqueue2を作る4段実装を加え、inlineの決定的probeと同じ2散乱・終端emitter寄与を比較。queue stateは44 B/rayで、512²時には2領域で22 MiBが必要。RTX 4070 Ti / driver 621.47、512²、3 scene × 3 seed、各31 resident標本。RGB・terminal hit mask・distance AOVは9組すべて一致した。更新したresident試行のinline/wavefront ms は Cornell 0.09626/0.15462、many_lights 0.07066/0.11162、specular 0.09114/0.14746。inline/wavefront比中央値0.623でwavefrontは約1.61倍の時間。many_lightsのqueue2は97,377 ray（37.2%）まで減ったが、二つのqueue、barrier、4段dispatchを回収できない。path depthが増えるだけではwavefrontが得とは限らず、材質計算の重さやindirect dispatchと合わせて評価する必要がある。直接照明/MIS、glass/rough、以後のbounceは未評価。[条件・全標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/measurements/wavefront-transport-2bounce.json)

queue2の `count/64` だけをconsumerのdispatch group数にする `ExecuteIndirect` 版も実装し、引数生成用compute dispatch、UAV barrier、引数bufferの状態遷移を含めて同じ9条件を再測定した。直接/間接dispatch時間比の中央値は1.000で、間接版が短い組4、直接版が短い組2、中央値同値3。queue2が37.2%のmany_lightsでも両者0.111616 ms。出力は全9組で完全一致した。余剰laneを省くgroup数は最大でも約63%減るが、consumer自体が軽いため、GPU上でdispatch引数を作って同期する負担を回収できなかった。間接dispatchは有効な手段でも、queue countだけで採用を決めず、consumerの仕事量と引数生成費を同じ計時範囲で比べる必要がある。[実装・条件・標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/wavefront-primary.md#二つの-compact-queue-で-depth-3-の終端-emitter-まで進む)

## sppの端数と影ray queueでSIMD fillはどう変わるか

Embreeを使うフルrenderで、64²の36灯sceneをspp 5/8/9、6 seed、各7 resident回で比較した。一次rayはpixel内sppを束ねるので、算術lane fillはwidth4/8で5 sppなら62.5/62.5%、8 sppなら100/100%、9 sppなら75/56.25%。しかしscalar plane経路に対する一次packet時間比は区間が広く、9 spp width8で中央値1.041でもpaired-bootstrap 95%は0.863–1.119。fillだけでは時間差を決められない。

影rayはpixel単位queueをflushする。width8のpacket lane fillは5/8/9 spp条件で73.1/79.8/81.5%。9 sppではscalar比1.082 [95%: 1.070–1.191]で速かった。tailを4未満/8未満ならscalarへ戻す方式も1.093 [1.038–1.159] / 1.086 [1.048–1.130]。ただし5/8 sppでは区間が1をまたぐ条件が多く、閾値が常に得とは言えない。tail<8はpacket fillを100%へ上げる代わりに約1.06–1.18万rayをscalarへ戻すため、packet稼働率単体で費用を表せない。

bounce rayは同じ実装で単発のまま。CPU packetとray classごとのqueueは、同一レンダーでも仕事の集め方が異なる。これは1 scene・単一worker・Embree APIの測定で、自作BVHに複数ray traversalを足した結果や他sceneへの一般則ではない。[全trial、lane count、再現コード](https://github.com/lagmajin/raytracing-research/blob/main/docs/measurements/embree/packet-spp-tail.json)

## AVX2で4 rayの現在nodeを束ねてもBVH8を置き換えられるか

自作BVHのbinary nodeを4 ray laneが別々に辿り、各roundで4つのnode boundsをgatherしてAVX2比較するprobeを作った。Cornell、36灯、294,912 triangle地形でcamera ray 16,384本とrandom ray 8,192本を別々に30 process pair。active node-lane fillはcamera 86.6〜100%、random 58.7〜81.6%。4-ray packetはbinary scalar traversalよりcameraで6〜24%短い条件があったが、既存のAVX2 BVH8 traversalより全6条件で50〜88%長かった。幅8がnode fanoutを2段まとめる効果と、rayごとのstack/bounds gatherの費用が、lane利用率だけで決められないことを示す。

全generated rayでhit ID・距離・法線がbinary scalar、4-ray packet、BVH8の三方式一致し、軸parallel rayと1〜12 rayの端数も照合した。測定はleaf intersection loopで、ray streamの再配置・shade・全renderは含めない。[条件、全標本、probe](https://github.com/lagmajin/raytracing-research/blob/main/docs/bvh-ray-packet.md)

ray groupingの費用を含めるため、4-bit Morton stable counting partitionでdirection、origin、direction+originのsort、gather、4-ray traversal、scatterをまとめて計時した。random rayのactive node-lane fillはorigin/combined keyで58.7→66.2%、81.6→84.2%、68.3→73.4%へ上がる場面があったが、時間は既存AVX2 BVH8の1.42〜2.36倍。8,192 rayでsort scratchも約1.19 MiB使う。camera streamは最初からlane fillが高く、sortingで時間が伸びた。sorting keyがlane fillを少し上げても、sorting・gather/scatter費用とBVH fanout差を含めると採否は変わる。[全標本・方法](https://github.com/lagmajin/raytracing-research/blob/main/docs/bvh-ray-packet.md#ray-grouping費を含める)

## D3D12 PIX markerでCPU区間とGPU workloadを混同しない

DX12のNsight Systems captureは、`--trace=dx12-annotations`を含めるとWinPixEventRuntimeで付けたcommand-list rangeを解釈できた。Cornell 64²の14個の非zero GPU markerではray dispatch中央値2.168 ms、readback copy 2.72 µs。CPU `dx12_pix_sum`ではdispatch marker 3.568 µs、copy marker 3.302 µsで、こちらはcommand recording側のPIX rangeである。GPUとCPUのmarker結果は別の時刻軸なので合算しない。

AS親rangeのCPU recording時間は32.78 ms、子rangeBLAS平均61.3 µs（2回）、TLAS 16.9 µs（1回）だった。親子を重ねているため各値を合計しない。一方、GPU `dx12_gpu_marker_sum`にはBLAS/TLAS rangeが出ず、AS GPU timestampは別のqueryで0.174 msだった。markerだけで全stageのGPU時間が揃うとは限らず、API PIX range・GPU marker・timestamp queryの計測対象を分けて記録する。[実装、capture条件、標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/dxr-shadow-stage-ablation.md#winpixeventruntimeでpix区間を付けた追試)


同じDXR ablationの raw rowsにある初回AS GPU timestampは、RTX 4070 TiでCornell 64²/256²/512²の各5 seed中央値が約0.16–0.18 ms、36灯sceneでは約0.20–0.23 msだった。modeを変えても値は近く、画面解像度にもほぼ依存しない。これは一process一回の構築時間で、resident traversalの反復時間とは別である。小さいray workloadではAS buildをdispatch計時へ混ぜず、初回費用と常駐費用を分けるのがよい。ただし2 scene・5 seedの観察であり、AS構築方式の優劣は示していない。[全条件とtimestamp](https://github.com/lagmajin/raytracing-research/blob/main/docs/dxr-shadow-stage-ablation.md#rtx-4070-ti-での再測定)

## 未収束画素の圧縮だけで何秒減ったか

近傍の分散で終了判定を変えると、画素ごとの標本数も変わる。そこで同じ判定から、全画面を起動して対象外を抜ける方式と、8×8のグループごとに未収束画素を詰めて間接実行する方式を作る。乱数は元の画素番号から生成する。直前の平均と分散は選別中に上書きせず、全グループの選別終了後に次の標本を生成する。

[室内シーンの比較条件](https://github.com/lagmajin/raytracing-research/blob/e6e482e/docs/aesthetic/grey-room.md#variance-guard-and-active-pixel-dispatch) は RTX 4070 Ti、1920×1080、各3回の中央値。起動と保存を含め、DXR のしきい値 0.18 では 2083 → 1871 ms（10.2%減）、Vulkan の 0.26 では 5964 → 5709 ms（4.3%減）。同一条件内では画素の評価回数も画像バイト列も一致した。両 API 間の優劣は比較できない。

選別は依然として全画面分必要で、リスト書き込み、同期、最後の行の空きスレッドが増える。Vulkan のしきい値 0.08 では平均12.97回（上限16回）を評価し、7112 → 7176 ms と短縮できなかった。試行数が少なく、分岐の偏りや経路ごとの負荷もあるため、損益分岐点は未確定。[GPU 平均と適応停止](../shading/frame-in-flight.md#最後の画像だけを読み戻せば速くなるか)も参照。

## 交差情報と影レイの領域を共有できるか

一つの頂点から次の方向を一つ、光源への影レイを最大一本だけ生成する場合を考える。交差判定、材質評価、影レイ判定を順番に実行すれば、材質評価が読み終えた交差情報の二つの float4 は、影レイの始点・終点距離と方向に再利用できる。画素ごとの領域を使うので、別のスレッドがまだ読んでいる他の画素には書かない。並べ替え用の索引を再利用するには、同じグループの全員が読み終えるまで同期する。

光路・交差情報・索引・影・累積を合わせて 10 本の float4 が必要だった設計を 8 本にすると、160 → 128 B/画素。1920×1080 なら 331,776,000 → 265,420,800 B で、差は 66,355,200 B（20%）。これはバッファ容量の計算値で、数値を丸める必要はない。読み書きの回数や実行時間が 20% 減るわけではない。

複数の光源に同時に影レイを出す、交差情報を後で再利用する、別のキューで材質評価と影判定を重ねる場合は、この寿命の仮定を見直す。[材質別キュー](shader-reordering.md#材質ごとにキューを増やすと何が増えるか)と同様、元の画素番号を保った上で比較する。

[実機での比較](https://github.com/lagmajin/raytracing-research/blob/fe0d10b/docs/aesthetic/grey-room.md#per-bounce-path-queues-and-shaderlab-finishes)では RTX 4070 Ti の Grey、DXR、8標本、4頂点で一体型 145 ms に対し、段階を分けた自動方式は 268 ms（各2回の中央値）。光の推定方法も変わるため、差をバッファ再利用の効果とは解釈できない。分割版の常時ソートと自動方式では線形 HDR が一致した。

## 一次レイを丸めずに光路を圧縮できるか

ピンホールカメラで開始時の重みが白、直前の方向の確率密度が不要なら、最初の交差でこの二つの値を保存する必要はない。二次以降は重みと方向を圧縮しつつ、同じ領域に一次方向を FP32 で置ける。わずかな角度差でも輪郭や細い隙間では最初に当たる物体が変わるので、一次の精度には意味がある。

例えば始点と有効フラグに 16 B、方向と散乱種別に 16 B、RGB 重みと確率密度に 16 B を使うなら、計 48 B。始点の枠を維持し、方向を八面体写像の 16 bit × 2、重みと種別を FP16 × 4、密度を FP32 にすれば残りは 16 B に収まる。計 32 B で 1/3 減る。全画面に一つずつ枠を置く 1920×1080 の例なら 33,177,600 B の差になる。ただし同じ領域を他の用途に使っていれば、実際に解放できる量は変わる。

これは容量の試算。八面体の復号と正規化の演算は増える。FP16 の上限を超える重みを切り詰めると高輝度の寄与が減る。鏡面や屈折では二次方向のずれも拡大しうる。平均誤差だけでなく、局所最大誤差と収束画像への誤差を併記したい。

## 隣のレーンは隣の画素を読んだか

再投影した画素の上下左右を照合するとき、隣のレーンが中心画素として読んだ値を使えるだろうか。画面の並びと実行レーンの並びが違ったり、深度差で再投影先が飛んだりする。候補レーンがその命令に参加し、履歴の読み出し先が要求したアドレスと一致するときだけ共有する。外れたら通常の読み出しに戻す。履歴は読み取り専用で、照合前に値を加工していないことが前提になる。

例として法線・深度と光量を各16バイト、4近傍すべてで両方が必要だとする。追加の論理読み出しは128バイト。3点を共有できれば32バイトで済む。これは命令上の試算で、キャッシュが既に吸収した転送まで96バイト減るわけではない。マスク、アドレス比較、レーン間転送、レジスタ保持が増え、異なるレーンでフォールバックが起きると実行時間が延び得る。近傍数を減らす案と違い、同じ順で演算できるので画素単位の一致を先に検査できる。

## 光源の木を測る前にデータの置き場所をそろえたか

光源を全走査する方法と木をたどる方法を比べるとき、別の差が結果を覆い隠す。例えば離散GPUで静的な材質表や三角形情報をホスト側に置き、ヒットごとに読み直す場合を考える。GPUに光路キューを置いても、参照先の配置は変わらない。

仮に256 MiBの表から1標本あたり32 MiBずつホストとのリンクを通って読むなら、48標本で1536 MiB。表を最初に丸ごとGPUへ転送して以後の再転送が不要なら256 MiBで済み、差は1280 MiB（約83%）。8標本で同量、1標本なら先送りせず全転送する方が重い。これは仮定したリンク通過量の試算。GPU内部の参照は残り、キャッシュ、統合メモリ、転送の重なりで損益は変わる。ホスト可視という属性だけでは物理配置は確定しない。

まず同じ乱数、同じ選択法のまま配置だけを変え、線形出力の一致と転送込み・描画単体の時間を記録する。次に配置を固定して選択法を変える。この段では乱数と光源の対応が変わり得るため、画素一致ではなく誤差と分散を測る。両段の合計短縮を木の効果にしない。[光源選択の確率](reservoir-di.md)も参照。

## BLASを保存すれば二回目から必ず速いか

同じ静的形状を別プロセスで何度も描くとき、下位加速構造（BLAS）を保存しておくと、N回の構築を1回の構築とN−1回の復元にできる。例えば10回なら構築回数は90%減る。一方、復元時にも入力照合、ファイル読込、ドライバー互換性検査、GPU転送、復元命令が残る。インスタンスが参照するGPUアドレスは起動ごとに作り直す必要がある。

仮に初回の保存費が300 ms、構築が50 ms、照合から復元までが35 msなら、再使用20回でようやく同額になる。復元に60 msかかる場合は回数を増やしても得にならない。さらに構築がシェーダーの準備と重なっていれば、単独のGPU時間を短くしても起動時間は縮まない。これは計算例で、実測では初回作成、キャッシュ無効、再利用を分ける。

特に入力の位置とインデックス順、構築フラグ、ドライバーの互換性を検査したい。照明の色だけ変わった場合、形状が同じでも材質表や光源選択表は更新する。破損時の再構築と、復元後の線形画像の一致も検証する。チェックサムは破損検出用なので、外部から取得した不明なGPUバイナリの信頼性までは保証しない。

## 原画像とミップの先頭を両方保存する必要はあるか

シーンの再読み込みを短縮するため、展開済みのテクスチャを保存する場合を考える。原画像とミップ第0段の画素値・型・配置が同一なら、保存する画素列は一つでよい。正方形で辺が2の累乗、全段を持ち、1画素のサイズが一定の場合、原画像を B バイトとすると、全段の合計は約 4B/3。原画像を別にも保存すると約 7B/3 になる。重複をなくすと約 43% 減る。これはテクスチャ部分の理論値で、形状を含む全体の比率は下がる。

例えば 2048² の RGB 各64ビットなら原画像は 96 MiB。二重保存の約224 MiBから約128 MiBへ減る。復元後に独立に編集するならメモリ上の複製は残り、96 MiB のコピーも要る。第0段が既に色変換・量子化済みなら同一性は成立しない。復元時間は元ファイルの検証、チェックサム、割り当て、並列デコードとの競合を含めて測る。保存量の削減だけで GPU 時間の短縮は予測できない。

## 待機中のメモリ予算で退避を判定できるか

同じ絵を描く時間が急に伸びたとき、GPU の時刻差だけからシェーダーが実行された時間を求めることはできない。途中の実行待ちも含まれる。サンプル境界の時刻、フェンスを待つスレッドの CPU 時間、ローカルと非ローカルの使用量、ローカルの予算を同じ試行で取る。別プロセスのエンジン利用率も同じアダプター・時刻に合わせる。

例えば待機中に 10 ms 周期で状況を調べると、1 秒の待機で約100回の起床が必要になる。250 ms 周期なら約4回で、タイムアウトによる起床は約96%減る。イベントで完了を通知すれば次の周期まで完了処理を遅らせる必要はない。これは回数の試算で、描画の高速化率ではない。

予算に余裕があり、共有側の使用量にも変化がなければ、持続的な予算超過という説明は弱くなる。ただし観測間の退避と再常駐、使用量の相殺は見逃す。WDDM の退避を立証するにはページングイベントと実行キューの時間軸を照合する。外部負荷が偏った一試行で、キャッシュ方式の優劣を決めない。

## 毛髪の代理三角形を減らすと何が変わるか

一本の直線区間を四角柱の側面で囲うと、四面を二分して8三角形になる。区間当たり1個の AABB にまとめれば、51,328区間では410,624三角形から51,328箱へ、加速構造に渡す要素数が87.5%減る。これは入力件数の計算。BVHの節点数やメモリ容量、実行時間に同じ比率は使えない。

四角柱の方式で最近接候補を捨てるたびに探索をやり直す場合、AABB の候補を同じ探索の中で棄却できる利点がある。代わりに細長い斜めの毛では軸平行の箱に大きな空間が含まれ、円筒の二次方程式を空振りする。さらに影レイで色付き透過を累積すると、最初の不透明な毛で探索を終える節約が失われる。透過率を重複して掛けないよう同一候補の再通知にも注意する。

比較では側面だけか端面も含むか、影の扱い、サンプル数を揃える。斜めからのシルエット検算と、毛束の暗さ・総描画時間の評価は別に行う。

## 円筒の箱は全方向に半径だけ広げる必要があるか

半径 r、単位軸 t、端点中心 p と q の直線円筒を考える。座標軸 k 方向に円盤が張り出す距離は r√(1−tₖ²)。座標単位ベクトルを円盤の平面に射影した長さに半径を掛ければよい。各端点の座標の最小・最大をこの量だけ広げると、側面と平らな端面を含む箱になる。球状の端や区間の途中で外に曲がる毛にはそのまま使えない。

長さが直径の4倍で x 軸に平行なら、三方向に r ずつ広げた箱の辺は (10r,2r,2r)、射影した箱は (8r,2r,2r)。体積は40r³から32r³に20%減る。表面積は88r²から72r²に約18%減る。これは理論例で、レイの向きや隣接箱との重なりで候補数は変わる。細長い斜めの区間では箱の大きさを軸の長さが支配する。

実装では軸長がゼロのとき広い箱に戻し、座標丸めを考慮した余白を加える。余白の経験則だけでは任意の座標範囲での包含証明にならない。同じ乱数で交差と画像を確認し、箱の体積の減少をGPU時間の短縮と取り違えない。

## 影の時間を半分にすれば目標に届くか

逐次実行する交差・材質・影の3段を考える。4バウンスを48回回すと576区間。各区間の開始と終了を独立に打つと1152個の時刻が要るが、隣接する境界を共有すれば577個で済む。64ビットの時刻なら読み出しは9216から4616バイトへ約50%減る。これは計測データ量の算数であり、実行時間の短縮率ではない。バリアやキュー整理はどちらの区間に入れたかを明記する。並列キューの重なりを単純に足してはいけない。

仮に描画1100 msのうち影が500 msなら、影の費用を半分にしても850 ms。影を全部消しても600 msなので、500 msを目指すなら光路自体を減らす必要がある。しかも影の一部だけに使える透過率表なら節約できる時間はさらに小さい。二次以降を終端すれば対応する材質評価と影も減るが、履歴の更新費と推定誤差が増える。透過率を記録する区間が狭すぎれば検索だけが残る。

レイ数は別走で画素ごとの整数値を記録すると、計数の負担を本計測から外せる。FP32で1ずつ加算する場合、画素ごとに2の24乗以内なら正確でも、全画面を同じ精度で足すと下位桁を失いうる。集計は64ビットで行い、画素の早期終了や材質内部の追加レイも区別する。


## 再接続の成功率が高ければ速くなるか

仮に候補100万件のうち幾何条件を通ったのが1万件、接続の遮蔽検査を通ったのが9900件なら、検査の成功率は99%でも全体で使えるのは0.99%。全候補で履歴を読み、接続には新しいレイも要る。成功1件で後続の探索を3本省けるとすると、検査込みの純削減は3×9900−10000=19700本。探索の種類や長さが違うため、これだけで実時間の短縮率は決まらない。

画素ごとに試行数と成功数を別々の32ビット値にすると3種類で24バイト。どちらも4095以下と保証できるなら、試行数＋4096×成功数をFP32一つに正確に収められる。最大値は2の24乗−1。3種類をRGBに収めると12バイトに半減し、1920×1080では読み戻し量が約23.7 MiB減る計算。4成分揃えのGPU内部と3成分の出力ファイルは容量を分けて数える。

4096試行になると成功側への桁上がりを後から検出できない場合がある。バウンスと標本数の上限を先に確認し、画素別に整数へ復号してから64ビットで集計する。計測のための追加読み書きを速さの比較に混ぜない。


## 12標本の4フレームは48標本と同じか

静止画で画素ごとの乱数次元・標本順・重みを固定する。12標本ごとに画像を表示しても、累積平均、偏差平方和、標本数、収束済みフラグを次のフレームへ持ち越し、表示用の処理がこれらを書き換えなければ、逐次更新の手順は48標本を続けて処理した場合と同じになる。フレームごとの乱数の振り直しや、途中で暗い標本を抑えてから画像を平均する方法では一致しない。

たとえば最初の12標本で収束する画素が半数、残りが48標本必要なら、4回とも最初から12標本ずつ処理する平均48標本に対して、収束を持ち越せば平均30標本。37.5%減る試算だが、単一の適応48標本と比べると標本数は減らない。4回の表示処理には追加費用がかかる。単独フレーム時間と最終画像までの累計を区別する。

有限精度では各寄与を一旦標本数で割り最後に戻す実装に注意する。12と48は比が2のべきなので正規数の範囲で同じ丸めになりやすいが、任意の分割や非正規数での一致は保証されない。被写界深度では毎回の焦点外の交差点が違っても積分対象が同じ限り同じ画素に足せる。カメラや照明が動く場合には履歴の破棄や別途の再投影が必要になる。

## 焦点外の近傍を何度解決するか

中心と周囲8点で各々5×5の外れ値処理を呼ぶと最大9回。中心だけ処理して周囲は蓄積平均と分散を直接読むと1回（最大8回省略）になる。新たに24点の深度・法線・分散を調べる。外れ値処理と平均は交換できず、焦点面をまたぐ色漏れや細部の消失に注意する。

[実験](https://github.com/lagmajin/raytracing-research/commit/df8eca7)のRTX 4070 Ti、フルHD、12標本上限で通常48標本に対する現像後8 bit平均絶対誤差は約4.16→3.21。基準は空間追加処理なし。Vulkan単発369→373 msで、上の理論回数から時間短縮は言えない。経路再接続の追加も表示誤差を改善しなかった。

## 4列の予約を整数1個でまとめられるか

64スレッドで4本のキューを作るとき、各列に1スレッドが最大1件を出すなら、件数は
各8ビットで足りる。4列を32ビット整数に詰めてWaveの和と排他的累積和を取っても
桁上がりはない。先頭が共有カウンタに和を加え、返された旧値を全員に配れば、
各自の累積和を足して列別の位置を復元できる。256件以上に増やすなら再設計が要る。

幅32で64レーン全員が出す場合、共有加算の呼出しは64→2。ただしWave内演算と配布が増え、
グループ同期は残る。[実測](https://github.com/lagmajin/raytracing-research/blob/fb9ad12/docs/junkshop-studio.md)
ではRTX 4070 Ti、フルHD、12標本上限のVulkanで集約単独404 ms（1回）、通常中央値343 ms
（5回）。画素一致でも時間短縮は未確認。発行命令数とGPU待ち時間の分解は今後の課題。

## 影キューを省くとどれだけ軽くなるか

1 バウンスで最大 1 本の影を調べる場合、材質段で直接可視性を判定すれば、起点と最大距離、方向、重みの float4 計 3 個を別段へ渡す必要がない。影 1 本あたり書き込み 48 B と読み出し 48 B、計 96 B の論理アクセスを省ける。実際の DRAM 転送量はキャッシュに依存する。深度 4、上限 12 spp で交差・材質・影を毎回起動するなら、主要 Dispatch は 144 回から 96 回に減る。影の交差計算自体は残り、材質段で保持する値は増え得る。

[実験](https://github.com/lagmajin/raytracing-research/blob/ce36c9a/docs/junkshop-studio.md#影段の軽量化と実行待ち)では RTX 4070 Ti、フル HD、常駐 10 枚の低負荷時中央値が Vulkan で 263.33 → 236.36 ms、DXR で 233.66 → 239.03 ms。最終画像は同じでも Vulkan の最大値は 304.44 → 336.63 ms に増えた。同じ統合版でも他プロセスのエンジン使用率が約 92% の別試行では Vulkan 中央値が 2222 ms だった。CPU のフェンス待機時間を GPU 時間に加算すると重複する。短い試行での順位と混雑時の待ちを分けて読む必要がある。

## どの段の影を統合するか

各段の交差・材質・影に3回ずつ起動する構成で、4段のうち先頭2段だけ影を材質へ統合すると、12標本で予定する起動は144回から120回へ16.7%減る。影レイ自体は残る。分離と統合を往復順で測り、両順で改善した段の組合せも全体で再測定する。

[RTX 4070 Ti の比較](https://github.com/lagmajin/raytracing-research/blob/a63f3a0/docs/junkshop-studio.md#バウンス別の影統合と非同期送信)ではフルHD、適応上限12標本、常駐10枚のVulkanで非同期分割送信を併用し、合計2516→2383 ms（約5.3%減）。最終HDRは一致したが最大は292→296 ms。DXRでは影を分離したまま送信を分割して2395→3550 ms。記録を重ねても送信や待機が増え得る。競合を固定していないので、起動削減だけによる差は未確定。

## 影の校正を毎回やり直す必要はあるか

同じ入力で最速の方式を探すなら、基準方式が勝った事実も保存する価値がある。GPU・ドライバー・実行ファイル・シェーダー・入力・設定で履歴を区別し、描き直した最終画像のハッシュも照合する。古い選定が今も最速とは限らない。

[実測](https://github.com/lagmajin/raytracing-research/blob/2289c28/docs/junkshop-studio.md#影方式の校正履歴とdxr先行送信)ではRTX 4070 Ti、フルHD、適応上限12標本で両APIとも基準を保存。初回の候補選別から次回の履歴照合へDXRは42.88→1.14秒、Vulkanは31.99→1.09秒。前者は別プロセス起動と負荷待ちを含み、どちらも本描画を除く。常駐10枚の中央値の差は各1 ms未満で最大時間はむしろ増えた。毎回入力が違えば照合費が余計にかかる。

## 同時起動を避けると何が短くなるか

同じGPU上で2本の重い描画を順番に通すと、GPU区間の遅延が減る代わりに、後続の開始待ちが増える。[RTX 4070 Tiの実験](https://github.com/lagmajin/raytracing-research/blob/70fcab3/docs/junkshop-studio.md#同時起動とバウンス別の影処理幅)でフルHD、適応上限12標本、DXRとVulkan各10枚を同時・直列・直列・同時で比較。GPU時間500 ms超は同時22/40枚、直列0/40枚。最終HDRは各API内で一致した。

一方、直列の後続待ちは7.19〜10.76秒。2件の完了は同時21.53/13.03秒、直列19.29/16.97秒で順位が入れ替わった。フレームの遅延、投入からの応答時間、全件の処理時間は分けて測る。外部の非協調ジョブがある場合の上限は保証できない。

## 描画のどこだけを排他にするか

2件の読み込みを並行し、GPU送信から完了までだけを排他にできる。交代間隔を短くすると最初の待ちは短くなるが、次のフレームとの境界に待ちが入る。[RTX 4070 Tiの比較](https://github.com/lagmajin/raytracing-research/blob/8354038/docs/junkshop-studio.md#gpu送信区間だけの排他と最終表示)で2枚ずつ交代すると40枚中11枚が500 msを超えた。

同じフルHD・適応上限12標本で10枚をまとめ、影の処理幅も変え、途中の表示生成を省くと、プロセス全体を排他にした場合に比べ2件完了の平均が17.14→12.51秒。10枚分の統計更新を残し、表示は最後だけにすると更新と表示の起動は20→11回。最終HDRは一致した。途中表示が必要ならこの省略は使えない。2反復の複合比較で、個々の効果と外部負荷は未分離。

## 初回のフェンス待ちで標本単価を測れるか

初回送信に構築などの準備が入ると、完了待ちを標本数で割った値には固定費も混ざる。これを後半に当てはめると分割が過剰になり得る。初回を除く場合も、先行記録済みのバッチには判断が間に合わない。12標本を6ずつ送る例では、最初の完了を観測した時点で残り6標本も記録済みなので、初期幅の選択が支配的になる。

[RTX 4070 Tiの単発実験](https://github.com/lagmajin/raytracing-research/blob/ddb06a7/docs/junkshop-studio.md#独立12-sppと外部負荷)では別プロセスの行列積と競合させ、影処理も変更。GPU時間の平均はDXRで505→481 ms、Vulkanで584→569 ms。各2回で最終HDRは一致した。Vulkanは両回500 ms超。分割だけの効果や任意の外部負荷での遅延上限は未確定。

## 常駐時にどこまで書き戻せばよいか

カメラだけを動かすなら、静的な形状の加速構造と材質をGPUに残せる。光源の明るさを変えると、光源のRGBに加えて抽選用の木も更新の対象になる。古い抽選確率を使いながら新しい確率で標本を重み付けすると平均まで変わり得る。

[17灯の実装例](https://github.com/lagmajin/raytracing-research/blob/df097f4/docs/junkshop-studio.md#常駐サービスと差分更新)では32ビット値でヘッダー4、光源ごとに16、内部節点ごとに24。光源変更で (4 + 17×16 + 16×24)×4 = 2,640 B を送る。繊維用の表まで含めた16,384 Bの全再送と比べ13,744 B（約84%）を省く。同じ指定を繰り返せば0 B。これは該当バッファだけの比較で、出力画像の読み戻しは残る。絶対指定を採るときは、編集先が変わったら前の値も戻す。独立に編集したシーンと、編集を解除したシーンの両方で比較する。

RTX 4070 Ti、フルHD、適応上限12 spp。プロセス起動からPFM保存・終了まで各1回はDXR 6.07秒、Vulkan 9.74秒。常駐の準備に4.90秒と8.54秒かかり、その後の同一要求10回の応答中央値は417 msと320 ms。APIごとに単発と同じPFMを得た。経路追跡は毎回行うので、起動費を分担する効果と転送量削減の効果はこの比較だけでは分離できない。

ガラスの奥が暗い場合はカメラと影の可視性を個別に確認する。同じ実験のメーターでは、カメラ経路を屈折させただけでは盤面が暗く、元の材質に合わせて影を通すと針が見えた。影レイを直進させるのは作品の設定を近似する選択で、[屈折経路を含む光輸送](light-measures.md)の一般解ではない。

## テクスチャを八分の一にすると何が速くなるか

RGBAの各成分をFP32で持つと1画素16 B。αを使わないRGBを5、6、5ビットで持てば2 Bで、論理容量は87.5%減る。この差は格納幅による。学習するのは色のどこに符号を多く配るかで、同じビット幅の等間隔量子化を基準に比較する。1個のReLUで傾きを途中から変える復号曲線を当てはめると、あるアトラス集合で5ビットの成分RMSEは0.005695から0.005532に減った。8ビットでは改善しなかった。

曲線の折れ点をまたぐと、補間後の復号と復号後の補間は一般に一致しない。今回は4点を個別に復号してから線形補間した。この費用がテクスチャ転送の節約を相殺する場合がある。

[実験条件と結果](https://github.com/lagmajin/raytracing-research/blob/6c62fea/docs/junkshop-studio.md#学習による標本配分とテクスチャ圧縮)ではRTX 4070 Ti、フルHD、適応上限12標本、Vulkanの圧縮単独でGPU中央値294.52→267.98 ms（5回）。48標本参照との線形RGB誤差は0.06495→0.06613。別の9回で13標本にすると誤差は0.06369まで下がったが、保存なしのGPU時間は基準12標本297.99 msに対して304.03 ms。メモリを減らせても同じ画質で短縮できるかは、標本数を振って確かめる必要がある。

### 元の色の刻み幅を残すと何が変わるか

8ビット値から作った正規化テクスチャなら、RGBA各32ビットの表をRGBA各8ビットにしても元の値は表現できる。これはベイクで中間色を作った部分や浮動小数点の補間結果まで同じになる保証ではない。粗さや金属度の変化で分岐が変わるので、テクセル単体の誤差と最終画像の差を別々に測る。

[法線付きガラスを含む実測](https://github.com/lagmajin/raytracing-research/blob/40d5d64/docs/junkshop-studio.md#法線付き粗面ガラスと高画質圧縮)ではRTX 4070 TiのVulkan、フルHD、適応上限12標本。FP32画像と同じ乱数列を使い、1テクセル2 Bの学習型量子化を4 BのRGB8格納に替えると線形RGBの差はRMSE 0.01327→0.00261。GPU中央値は272.44→284.49 msへ増えたが、FP32の296.24 msより約4%短い。対応バッファはFP32の約四分の一で済む。7回の単一視点の比較で、暗部の連続階調やHDRの入力には同じ精度を期待できない。

## 勾配から復元するときに何回反復するか

基準画像 b と右・下向きの隣接差 g を使い、λ‖u−b‖² + ‖Du−g‖² を最小にする。
D は画像内に両端がある辺だけの差分。λ > 0 なら解は一意で、ヤコビ反復では
各画素の分母が λ + 隣接数になる。正解との差の最大絶対値は実数演算の1反復ごとに
最大 4/(λ+4) 倍。画像端では隣接数が少ないので、同じ上界でよい。

初期誤差の1%以下を保証する十分回数は λ=0.1 で187回、1で21回、4で7回。
0.1から1に変えると166回（約89%）減る計算だが、基準画像寄りに解そのものが変わる。
これは連立方程式の誤差であり、レンダリング参照画像との誤差を保証しない。
FP32では丸めによる停滞もある。GPU時間には勾配を得るための追加の追跡も含める。
[多重格子の演算と起動回数](../physics/multigrid-fusion.md)も参照。

## 繊維を何層まで正確に追うべきか

同じ無彩色の透過率 T (0<T<1) を持つ繊維が n 本あり、散乱を無視した直達成分だけを考える。
最初に一様乱数 U を一つ引き、累積透過率が U 以下になったら終了し、それ以外では最後に1を渡す。
生存確率は T^n なので期待値は合うが、n=1 でも分散 T(1−T) が生じる。

最初の1本を確定的に評価し、以後のしきい値を U T にするとどうなるか。
n≥1 で生存確率は T^(n−1)、生存時の重みは T。分散は T^(n+1)−T^(2n) まで下がり、1本ならゼロ。
n=0 は1を返す。T=1/2、8本で途中終了できるとき、期待評価本数は全評価8本に対し、
最初から抽選なら 1+1/2+…+1/128 ≈1.99 本、1本確定なら 1+1+1/2+…+1/64 ≈2.98 本。
後者でも約63%減る理論例。交差候補を重複計上せず、全層が同じ T で、乱数が経路と独立な場合を想定した。
色付き透過、有限乱数、発散するレーン、適応停止による偏りは別問題。実時間の短縮率には換算できない。

## 同じ材質を何回読むか

32レーンのうち12・8・5・7本ずつが同じ4個の材質IDを参照するとする。各材質で共通の定数が15語なら、全員が読むと480語、[WaveMatch](https://microsoft.github.io/DirectX-Specs/d3d/HLSL_ShaderModel6_5.html)でID別に先頭だけが読むと60語。論理上は87.5%減る。ただしグループを作って15語を配る処理が加わる。UV、法線、接線など交点ごとに違う量は共有できない。全員別IDなら削減はゼロ。同じアドレスの読出しが既にまとめられるGPUでは、この比率から帯域や描画時間は推定できない。

もう一つの例は空キュー。12標本×4バウンス×3段で各標本の最初だけ直接起動すると、間接起動は132回。毎回16バイトの引数を別のバッファに移す方式なら計2,112バイト。件数ゼロでコマンドを省いても、引数の転送と前後の同期は残る。全画面を処理する場合、起動幅をゼロにする場合、[件数で起動を省く場合](https://learn.microsoft.com/en-us/windows/win32/api/d3d12/nf-d3d12-id3d12graphicscommandlist-executeindirect)を分けて測りたい。空率だけでは勝敗は決まらない。

## 小さな推論ではどれだけ余白を計算するか

画像フィルタが画素ごとに特徴8個から中間12個を経て係数3個を出す場合、密行列の積和は8×12＋12×3で132回。中間16個、出力4個までゼロを詰めると192回。全辺が16の倍数というタイル制約で入力と出力まで16個にすると512回。本来の項は25.8%しかない。これは行列の寸法から数えた比率で、GPUの稼働率や実命令数ではない。

一方で重みを半精度にすると、バイアス込みで元の147個×4バイトから、中間16・出力4の212個×2バイトへ、588→424バイトと約28%節約できる。小さい重みが既にキャッシュに載り、入出力は単精度のままなら、画素当たりの入力32バイトと4成分出力16バイトは変わらない。データ型だけから時間短縮は予測できない。

[協調ベクトル](https://github.com/KhronosGroup/GLSL/blob/main/extensions/nv/GLSL_NV_cooperative_vector.txt)と[協調行列](https://github.com/KhronosGroup/GLSL/blob/main/extensions/khr/GLSL_KHR_cooperative_matrix.txt)の比較では入力変換・共有メモリ・同期を含める。余白をゼロにしても丸め順と精度は変わる。余ったレーンも行列演算と同期に参加させ、範囲外への書込を防ぎ、係数の和・最大誤差と終端の番兵を別に検査する。

## 光源木の先頭は上位段か

二分木を深さ優先で格納すると、根の直後に左部分木が並ぶ。上位3段を共有メモリに置くつもりで先頭7節点を読んでも、右部分木の根を含まないことがある。幅優先で内部節点に番号を振り直すと上位3段は最大7節点の連続区間に入る。片側が葉なら余った枠により深い節点も入る。左右を入れ替えず、内部の参照番号だけを更新すれば、同じ乱数を同じ枝に割り当てられる。

各節点で左右の候補を合わせて96バイト読み、64レーン全員が3段を1回ずつ降りる例では、レーンごとの要求は64×3×96＝18,432バイト。事前に7節点を共用すれば元の配列からの取得は672バイトで済む。1レーンしか働かないと288バイトから672バイトへ増える。これはスコア用データだけの試算で、キャッシュ・同時読出しを経た外部転送量ではない。共有領域からの読み直しと同期も要る。比較では元の順序、幅優先のみ、幅優先と共有を分け、光源番号と画像の一致も見る。

## 短いタイルにも同じ幅が必要か

原点・方向・重みをそれぞれ16バイトで持ち、64画素ごとに3項目をまとめる。127×97画素の最終タイルは31画素。64個ずつ確保する場合と比べ、末尾だけ実幅を使えば33×3×16＝1,584バイト節約できる。画素数が64の倍数なら節約はゼロ。

画素 i の属するタイルの先頭を b、実幅を w、項目番号を k（0〜2）とすると、先頭からの要素番号は 3b + kw + (i−b)。カメラと散乱処理がこの位置へ直接書けば変換パスは不要で、全画面を項目別に並べた場合と同じ容量になる。後から別バッファへ変換すると、1920×1080では読み書きだけで約199 MB増える計算。直接書く場合もアドレス計算とキャッシュの効き方が変わるため、速度は機器別に測る必要がある。


## 最終交点まで属性を遅らせると何を省けるか

最近傍交点の探索中には、後からより近い交点に置き換わる候補がある。候補ごとの距離とIDだけを保持し、最終候補で法線とUVを解決すれば、採用されなかった候補の属性計算を省ける。透過マスクの判定にUVが必要なら候補ごとに評価する必要がある。外部にUVを返すAPIも値を省けない。

64²、32 spp、深度6、1スレッド、5 seedをABBA順で測った一例では、Cornellの描画時間の中央値は199.303→187.239 ms、差12.064 ms、約6.1%減。画像ハッシュは各seedで一致した。法線など属性全体を遅延した比較であり、UV単独の費用ではない。単一マシンと小シーンの実測で、テクスチャや透過マスクの多いシーンには一般化できない。詳細は[実験記録](https://github.com/lagmajin/raytracing-research/blob/main/docs/issue-129-uv-audit.md)を参照。

マップが一つでもあると全ての最終交点でUVを計算する方式を、ヒットした材質に応じて切り替えるとどうなるか。Kitchen（320×180、8 spp、12スレッド）のあるシードでは 2,592,058 回から 525,988 回へ約79.7%減った。ところが通常の影処理で2シード各5回の描画中央値は330.12→330.26 ms。計算回数が減っても材質を読む負担と分岐が増える。今回の測定ではその費用と計測変動を分離できない。布の手続き的な凹凸など、色マップがなくてもUVを参照する処理にも注意が要る。

## 同じ画素を違う順で処理すると速いか

8×8内の座標を転置すれば、隣接スレッドが担当する方向を入れ替えられる。画素を鍵に乱数を作り、各画素の書き込みが独立なら、全単射なので標本もレイ数も減らさず試せる。物理レーン配置やキャッシュ命中の改善は保証されない。

[Kitchenの実測](https://github.com/lagmajin/raytracing-research/blob/9437701/docs/issue-130-kitchen.md)はRTX 4070 Ti、フルHD、4 sppで各方式64回。画像一致でDXR中央値18.542→18.231 msだが、往路の差は0.032 msだけ。Vulkan中央値13.910→13.857 msでもP95は15.351→23.801 msに増えた。起動単位の変動があり、中央値の小差を恒常的な短縮として足し合わせるのは早い。

## 平坦な場所では隣の分散を読まなくてもよいか

平均輝度の上下左右との差が小さければ、中心の分散だけで次のパスに残すか決める案を試した。近傍の輝度は読む必要があるため、分散の読み出しが減っても判定全体が安くなるとは限らない。滑らかな暗部でまれな寄与を見逃す可能性もある。

[KitchenのフルHD比較](https://github.com/lagmajin/raytracing-research/blob/835f94a/docs/issue-130-kitchen.md)ではRTX 4070 Ti、最大16パスでVulkanの画素パス数が29893023→29659746、GPU中央値931.651→914.042 ms。48パス参照に対するMSEは約0.062%増えた。DXRでは画素パス数が約0.53%減っても225.878→229.018 ms。各4回で負荷変動は未分離。均等配分と比べた改善率を既に分散で選別している実装に当てはめると、追加で節約できる量を過大評価しやすい。

## 最大のテクスチャを一枚だけ大きくする費用

全層を最大寸法に揃えるテクスチャ配列では、一枚だけ辺を512から2048にすると、同じ形式・層数の第0段全体が16倍になる。[JunkshopのDXR検証](https://github.com/lagmajin/raytracing-research/blob/277e30b/docs/junkshop-studio.md)では140 MiBから2240 MiBに増え、ガラス越しの文字は解像度だけでは改善しなかった。例外的に大きな画像は別配列に分ける余地がある。

一方、第0段しか参照しない経路では下位段を作らず、512角で配列のデータ量を195,887,104から146,800,640バイトへ約25%削減できた。比較した出力はバイト一致した。これは配列の容量差で、GPU全体の使用量や描画時間の削減率ではない。暗黙のLOD選択やトライリニア補間で下位段を使う経路には適用できない。

## 頂点数を数えるためにもう一度走査しても得か

三角形と四角形から非インデックス頂点列を作るなら、最終頂点数は三角形数の3倍と四角形数の6倍の和になる。形状タグを一度読んで容量を予約すると、頂点列の成長に伴う再確保と既存要素の移動を省ける。最終的な頂点データの量は減らない。

Junkshopの例では3,200,053三角形、1頂点160バイトで1,536,025,440バイト。仮に構築途中で半分を1回コピーするだけでも約768 MBを読み、同量を書き直す。これは試算で、実際の再確保回数は標準ライブラリの成長方針に依存する。

[フルHDのA/B測定](https://github.com/lagmajin/raytracing-research/blob/398ca0e/docs/startup.md)では、RTX 4070 Ti搭載機でVulkan用のCPU頂点展開が中央値1,081 msから435 msへ約60%短縮した。起動から保存・終了までは5.32秒から4.10秒。後者には読み戻し方法など別の変更も含む。3回ずつのPFMは全バイト一致した。GPUの交差判定が速くなったという結果ではない。小規模な入力や既に頂点数が分かる形式では、追加走査を入れる利点は小さい。
