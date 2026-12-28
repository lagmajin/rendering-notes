# 全体 fallback を先に検出すると、破棄する G-buffer を作らずに済むか

## 疑問

一次可視性をラスタライズし、曖昧な交差をレイで補う方式では、fallback の範囲をいつ決めるべきか。fallback が画像全体に及ぶなら、ラスタライズを始めてからその条件を見つけると、後で捨てるバッファを作ってしまう。

## 条件

近面をまたぐ三角形は、クリッピングなしでは画面上の範囲を正しく作れない。複数プリミティブの深度比較を同じ G-buffer に集める方式で、その一つが全画像の BVH fallback を要求するなら、先に描いた部分も最終画像には使えない。

## 考え方

G-buffer を確保・塗り始める前に、シーン全体の材質・形状対応と投影深度を走査する。クリッピングが必要なプリミティブが一つでもあれば、G-buffer を作らず全画素を既存レイ経路へ送る。対応できるシーンなら、その後に通常のラスタパスへ進む。

この事前検査はプリミティブ数に比例する走査を一度加える。一方、fallback が決まった場合は、ラスタ化した bounding box 内の画素処理と G-buffer 書き込みを省ける。したがって、時間の節約が生じる条件は「全体 fallback が起きること」と「先に始めたラスタ作業が十分大きいこと」の両方である。検査だけで primary ray や shadow ray が減るわけではない。

画素ごとの曖昧さなら全体 fallback にせず、その画素だけを BVH へ送ればよい。全体検査は、near-plane crossing のように画像全域で投影結果の正しさを保証できない場合に使う。

## 透視投影の NDC をクリップ座標へ戻す

頂点シェーダー内で先に正規化デバイス座標を計算し、その値をそのまま `gl_Position.xy` へ入れながら `gl_Position.w` にカメラ深度 `d` を設定すると、ラスタライザーが行う透視除算でさらに `d` で割られる。書いた `x_ndc` に対し、実際に使われる値は `x_ndc/d` となるため、形状が深さに応じて縮む。

目標とする座標が `x_ndc = x_camera/(d·s)` なら、同次クリップ座標は `x_clip = d·x_ndc = x_camera/s` とする。同様に `y_clip = d·y_ndc` とし、`w_clip=d` を維持すれば、透視除算後に意図した NDC が得られる。あるいは、投影行列を使う場合は、行列がクリップ座標と `w` を一緒に作る。

これは同次座標の定義から従う式であり、特定 GPU の最適化や速度測定ではない。Vulkan の仕様も、クリップ座標を `w` で透視除算して NDC を作り、その後ビューポート変換を行う順序を定めている。[Vulkan 仕様: Vertex Post-Processing](https://docs.vulkan.org/spec/latest/chapters/vertexpostproc.html)

## 観察と未確認点

事前検査は画素値を変える処理ではなく、同じ全体 fallback の判断を G-buffer 作成より前へ移す制御である。採用を決める前に、全体 fallback が起きた時の捨てるラスタ処理と、通常シーンで増える事前走査を別々に測る。出力一致も確認する。画素ごとに fallback できる曖昧さと、近面横断のようなシーン全体の不成立条件を分ける。

ここでは一般原理を記録した。具体的な実測値や普遍的な損益境界は示さない。小さい画面や少数プリミティブでは追加走査が節約を上回ることもあり、GPUや確率カメラ標本の挙動にも別の測定が必要になる。

## 同じ中心レイの Hit は一度だけ求めて再利用できる

画素中心の交差結果をガイド出力にも使い、同じ画素中心レイを beauty の一次bounceでも使うなら、両者が同一のレイ・同一のシーン状態を参照することを保証した上で Hit を一度だけ計算できる。hit distance、primitive/material ID、シェーディング法線など、後続処理に必要な属性を渡せばよい。これは幾何交差の計算回数を減らすが、異なる標本の交差結果を近似する手法ではない。

DXR probe 7 の実験では、1 sppの中心サンプルに限定してガイド用 `centerHit` を一次bounceへ渡した。対照は同じ画素中心レイを再度交差する。32×24 smoke sceneでbeauty PFMとprimitive/material IDは完全一致し、raw guideの最大差は2.3841858e-7だった。GPUカウンターが数えた一次交差呼び出しは、対照の2×画素数から再利用の1×画素数へ半減した。小さな差は、ガイド点とbounce点を別々の浮動小数点演算で再構成する経路が残るためで、AOVの比較許容値を明示して確認した。

RTX 4070 TiでCornell sceneを512×512に拡大し、1 spp、depth 5、同じseedを使った9組の交互順比較では、GPU dispatch中央値が再交差0.329728 ms、再利用0.302080 msだった。ペアごとの時間比中央値は再交差/再利用=1.1204。再交差側に0.612352 msの外れ値が1件あり、単一scene・少数pairの結果なので一般的な高速化率とは言えない。交差回数の半減は実装上確認できても、最終時間差は後続の材質・影処理やdispatch費用に依存する。

この再利用が正しいのは同一rayだけである。jitterされた画素標本、DOF、モーションblur、別時刻のrayでは中心Hitが対象rayの交差ではない。一次Hitを別のrayへ流用するとsilhouetteや可視面が変わるため、実験CLIは1 spp・画素中心・固定sceneの条件に制限している。実運用ではray identityに加えてscene/TLAS更新状態も一致する必要がある。

再現条件とテストは [raytracing-research のAOV note](https://github.com/lagmajin/raytracing-research/blob/main/docs/aov.md) と `tests/dxr_id_aov_cli.py` に記録した。

## 透明な最前面を「miss」にまとめてよいか

幾何交差の候補をそのまま可視面と見なせるのは、その材質が不透明だと確認できた場合だけである。画素中心の同じレイで候補プリミティブを再交差し、UVと法線を復元できれば、色テクスチャや通常のシェーディングは既存の処理へ渡せる。色の参照は面の可視性を変えないため、global albedo mapもこの段階の候補判定には影響しない。

一方、opacity mapが透明と判定した交点は「何にも当たらなかった」ことを意味しない。その後ろに別の面があるかもしれない。透明な候補を却下した時は、そのレイをシーン全体のBVHへ戻す必要がある。BVH側が透明な面を順に飛ばし、次の不透明面か本当のmissを決める。最前面の候補を単純に捨てて背景色を返すと、背面の物体まで消える。

この安全策では、不透明候補なら候補プリミティブの交差だけで済むが、透明候補ではその交差に加えて全体BVH探索も発生する。透明な面が多い条件では二重の仕事になり得る。計算量を減らす目的なら、透明面の割合と交差回数を別に測り、正しさを優先するfallbackが利益を失う条件も示す。

しきい値付近では保存形式の精度も条件に含める。たとえば十進数 `0.35` はfloat32で約 `0.349999994` になり、doubleのしきい値 `0.35` と比較すると小さい。値を「同じ小数で書いた」ことだけで境界の分類が一致すると決めつけず、通常のBVH経路と候補経路が同じ補間、UV変換、しきい値比較を使うことを確認する。

## 一次レイ数が減ってもハイブリッドが速いとは限らない

画素ごとの一次交差をラスタ深度で置き換えると、回避した一次レイ本数は数えられる。しかし、ラスタのクリア、三角形走査、G-buffer書き込みと後続passの費用も払うため、レイ数だけから時間短縮は決まらない。

RTX 4070 TiのD3D12 probeで、同じBLAS/TLAS、同じ画素中心、同じ固定面光源サンプルと影判定を使い、`scenes/triangles.rt` の三角形/quadを64×64と512×384で比較した。各modeを一度warm-upした後、別processで7組を交互順に実行した。時間区間はfull-primary側では一次RayQueryと影compute、hybrid側ではG-buffer clear/raster/transitionと影computeを含み、AS構築・PSO準備・readback・ファイル出力は除いた。

| 画素数 | full-primary時間中央値 | raster-hybrid時間中央値 | ペア比 `full / hybrid` 中央値 | 一次RayQuery数 `full / hybrid` |
|---:|---:|---:|---:|---:|
| 64×64 | 0.008192 ms | 0.010240 ms | 0.727 | 4096 / 0 |
| 512×384 | 0.030720 ms | 0.032768 ms | 0.939 | 196608 / 2 |

両解像度で全primary RayQueryをほぼ省いた一方、hybridの時間中央値は長かった。小さい画面では固定ラスタ費用が目立ち、512×384でもこの単純な三角形sceneでは節約分を上回った。後者はhybridに0.053248 msの外れ値が一つあり、7組は小標本なので一般的な損益境界や高速化率とはみなさない。visibility TSVはbyte単位で一致し、PFM最大絶対差は64×64で2.98e-7、512×384で3.58e-7だった。これは限定した直接光probeの同一API内測定で、通常のpath tracerや他APIとの速度順位には一般化しない。

再現コマンド、各process timestamp、paired ratio、PFM差分は[研究repositoryの測定ノート](https://github.com/lagmajin/raytracing-research/blob/main/docs/dxr-hybrid-primary.md#same-device-full-primary-comparison)と[JSON](https://github.com/lagmajin/raytracing-research/blob/main/docs/measurements/dxr-hybrid-primary-64-512.json)を参照。

## 重なりの強い面では、描画順で早期深度棄却が変わるか

一次レイ数を減らせるかだけでなく、ラスタ化が何枚の重なり面を処理するかも損益を左右する。64枚の全画面受光quadを奥行き方向に積み、遮蔽quadと面光源を足した132三角形の不透明sceneを作った。64×64と512×384の各解像度で同じgeometry・BLAS/TLASを用い、通常順・front-to-back・back-to-frontではラスタ用頂点バッファだけを並べ替えた。PSは`discard`も`SV_Depth`も使わず、depth writeと`LESS`比較を有効にした。各順序をwarm-up後、front/backを7組交互に計時した。

| 解像度 | front-to-back中央値 | back-to-front中央値 | 対ごとのback/front比中央値 | 全pixel出力差 |
|---:|---:|---:|---:|---:|
| 64×64 | 0.017408 ms | 0.038912 ms | 2.375× | visibility差0、PFM最大差0 |
| 512×384 | 0.048128 ms | 0.774144 ms | 15.383× | visibility差0、PFM最大差0 |

これはこの全画面重複sceneで、手前側の面を先に描くと後続面をdepth testで早く落とせることと整合する。GPU timestampはCPU sort・ラスタ頂点bufferの作成/転送を含まないため、動的sceneの総時間利益とは言えない。粗いmesh順序を使う場合も、depth orderingを事前に持つ費用と並べ替え頻度を測る必要がある。

一次RayQueryはfull-primaryの4096 / 196608回から、raster-hybridの56 / 318回まで減った（98.63% / 99.84%削減）が、別の同一API比較ではfull-primaryが0.009216 / 0.100352 ms、hybridが0.035840 / 2.64909 msだった。つまりprimary queryの大半を省いても、過剰なラスタ仕事のため遅くなり得る。valid shadow rayは64×64で3616本で、4096 pixel出力行とは別の数である。GPU mode間のvisibilityとPFMは完全一致し、offset-originのCPU参照とも3616影行すべて一致した。raw sampleと比較条件は[raytracing-researchのD3D12 probe note](https://github.com/lagmajin/raytracing-research/blob/main/docs/dxr-hybrid-primary.md#layered-overdraw-and-raster-submission-order)にある。

同深度の別材質面は別問題だった。大きいquad ID 0に小さいcoplanar quad ID 1を重ねた64×64 fixtureでは、rasterの各順序でCPU/BVH IDと1406画素が不一致、visibilityも244画素不一致だった。full-primary queryもvisibilityが244画素異なり、全モードが非zeroで終了した。異なる交差順序で同じ深度の勝者を同じにする保証はなく、安定ソートやscene IDで常に一致する一般tie規則を仮定できない。これはshared edgeの曖昧さとは別の、重複面の診断例である。

## 影レイの終点をoffset後の原点から作り直す

影レイの始点だけを法線方向へずらし、方向と長さは受光点からのままにすると、実際に使う始点・方向・終点が同じ有限線分を表さない。64×64の積層fixtureでは、共有CPU probeの旧式で二隅 `(0,63)` と `(63,63)` が遮蔽と判定された。最初のhitは遮蔽物ではなく、選択した発光quad ID 65で、hit distanceが`tMax`より約`9.30e-10`小さかった。これはfloat丸めで発光面自身が有限区間の内側に残ったendpoint self-hitだった。

probe用の比較式では、`origin = p + n·1e-7`を作った後で`delta = lightSample - origin`、`distance=|delta|`、`direction=delta/distance`を再計算し、`tMin=1e-7`, `tMax=distance-2e-7`とする。旧式と比べ、CPUのvalid shadow 3616本とDXRの可視性は全件一致し、3390可視・226遮蔽になった。選択光源の終端付近だけを無視する対照と異なり、サンプル終点を幾何線分として一致させる方法である。別の近接遮蔽物は両式とも遮蔽のままだった。

この小さい定数はprobeで原因を切り分ける値で、本番rendererの`Scene::direct`はoffset originから距離を再計算する一方、別の`tMin`と終端marginを使う。endpoint toleranceは発光面や浅い交差角で本物の遮蔽物を落とし得るため、probeの完全一致だけで本番定数を選んだり、すべてのsceneで自己交差が解消すると主張したりしない。[shadow endpointの一般的な誤差説明](shadow-roulette.md#影レイの終点を少し縮めても光源に当たるのはなぜか)と、[probeのoffset-origin切替・近接遮蔽物テスト](https://github.com/lagmajin/raytracing-research/blob/main/docs/dxr-hybrid-primary.md#shadow-segment-endpoint-arithmetic)を併せて参照。

## 複数面光源の影記録は画素と光源の組で識別する

一画素に複数の面光源を足すと、影の診断行を`(x,y)`だけで区別できない。同じ画素から光源ごとに別の線分を調べるので、キーには少なくとも光源primitive IDを含める。CPU・DXR・Vulkanの比較では、`(x,y,light_primitive_id)`をキーにし、source primitive、可視性、遮蔽物ID、遮蔽物距離も比較した。影レイを発行しないcosine-zeroの組は記録から除外するため、全画素数と有効な影レイ行数は別に数える。

32×24の9灯sceneでは全画素は768、denseな画素×灯数表の容量は6,912行だが、条件を満たす影レイは3,834本だった。32 byte/recordなら診断表は221,184 byteで、44.5%の枠は使われない。CPU・DXRの各行と画像を照合し、Vulkanも同じscene geometry/cameraの別エンコードで比較した。offset-origin線分ではCPU/DXRが3,834行すべて一致し、PFM最大絶対差は1.31×10⁻⁶、CPU/Vulkanは可視性差0、最大差1.37×10⁻⁶だった。小さい差はfloat32の補間と計算順の範囲で、厳密な画像バイト一致ではない。

画像だけが必要な経路では、画素×灯数の可視性表・書込み・readbackを省き、32 byteのdummy descriptorだけを置いた。二灯sceneで診断ありとのPFM差は0だった。これは診断用メモリを避けた確認で、時間短縮は測っていない。逆に、ログを省くことは影レイを省くことではない。9灯fixtureの診断表上限は、128 MiBを超えたら停止し、`--no-visibility`では画像のみ続行する。

終点の重なりは、別光源による真の遮蔽と分けて試す必要がある。9灯fixtureでは古いsegment式で、light primitive 12への9行が、終点で重なるprimitive 4に遮られた。D3Dのこの比較でPFM最大差は0.04694だった。CPU/Vulkanの古い式では、選択中の発光体そのものを終点直前にhitとする差も含まれ、同じfixtureでCPUとの可視性差は268行になった。どちらも、offset後のoriginから光源標本まで距離と方向を作り直すと解消した。原因と件数がAPIで異なるため、片方の枚数を別APIへ一般化しない。

それでも別の発光面を一律に無視してはいけない。near/far emitter fixtureでは、near lamp primitive 1がfar lamp primitive 2への中心影線分上にあり、CPU・DXR・Vulkanの808行で可視性差が0、far lampへの中心レイはprimitive 1で遮蔽された。終端近傍で除外してよいのは選択中の光源の交差であり、他の光源IDは実際の線分上にあれば遮蔽物になり得る。比較条件・テストは[DXR側のmulti-light probe note](https://github.com/lagmajin/raytracing-research/blob/main/docs/dxr-hybrid-primary.md#multiple-area-lights-and-per-light-visibility-records)と[Vulkan probe note](https://github.com/lagmajin/raytracing-research/blob/main/docs/nri-vk-gbuffer.md)を参照。

## 自己交差を避けると吸収距離まで短くなるか

平らな液面を通して底を見る。自己交差を防ぐためレイの始点を法線方向へδ進め、
そこから底までしか吸収を積分しないとどうなるか。底が平行で屈折後の余弦がu、
厚みがdなら、経路長は d/u から (d−δ)/u に縮む。均質な吸収係数μの下で、
透過光の比は exp(μδ/u)。厚みが同じでもメッシュの大きさでδが変わる実装では、
見た目が変わり得る。

[平面でのGPU試験](https://github.com/lagmajin/led-research/blob/8d09db854d1e7343c9da317e1c05e75f8706d67e/experiments/combustion/130-table-optics/note.md)で、厚み20 mmと2 mmに対し
吸収係数を172、1720 m⁻¹にして光学厚みを合わせた。正面の理論値は共通の0.03141143。
半幅8 mの平面でGPU平均は0.03179479と0.03559446に分かれた。
実変位73.676 µmで説明できる一方、小さな液面メッシュでは最大0.191 µm未満だった。
同じ数値を全シーンに当てはめることはできない。

平行面なら追加の交差判定なしに積分距離を解析的に照合できる。面積と厚みを別々に変え、
誤差が交差回避の長さに追随するかを見る。曲面や縁では横ずれで交点そのものが変わるので、
指数を一律に掛けて補正する根拠はない。処理時間への効果は未測定。

## 吸収だけの区間で乱数を使う必要はあるか

一様な媒質で散乱も内部発光もなく、区間長 L が分かれば、透過率は T = exp(−μL)。一様乱数で確率 T のときだけ光路を残すと、単位入射に対する条件付き分散は T(1−T) になる。重みを直接 T 倍すれば、この区間の生死判定用の乱数は1個から0個になり、区間に由来する条件付き分散も0になる。屈折・反射を選ぶ分散は残る。

代償は早期終了の機会。例えば光学厚み3.44の区間を通る1万経路なら、生存抽選でその先へ進むのは期待値で約321本。重みを掛ける方式は別の打ち切りがなければ1万本進む。時間短縮を意味しない。これは理論上の本数で、有限精度のアンダーフローやGPUの分岐は含まない。

距離の誤りを検出するには、同じ乱数で吸収あり・なしを対にして、透過側の推定値の比を T と照合する。屈折率が一定で光路が一種類なら界面の抽選誤差が相殺される。吸収の切り替えで乱数を余分に消費したり、光路長の異なる経路を混ぜたりすると、この検査は成立しない。

## 同じ視点なら一次可視性も同じか

固定した室内で光源や間接光の乱数だけを変えるなら、画素中心の一次交点は変わらない。Vulkan の例では9回のラスタライズを1回にできる。省けるのは8回（88.9%）で、輪郭を補うレイや照明計算は残る。

画素内で視線をずらす場合は事情が違う。初回に見えた面を視点基準で n・X = 1 と保存すれば、次の単位方向 d で平面までの距離は 1/(n・d)。有限の面を外れたり手前に別の物が入ったりするので、少し余裕を持たせた距離まで最近接交点を探索し、外れたら通常の探索に戻した。フルHDで深度と平面の保存に約31.64 MiBを追加し、探索回数は減らない。

RTX 4070 Ti、フルHD、各4回のGPU時間中央値。画面上の反射候補を深度で絞る処理も同時に有効化した。寝室では固定標本の Vulkan が 1412.59 → 1018.37 ms（27.91%短縮）、視線をずらす DXR が 850.61 → 885.16 ms（4.06%増）。各方式内の新旧HDR出力は一致した。API間の優劣や反射処理単独の効果はこの比較から分からない。まず同じ計算を丸ごと省けるかを確かめたい。[実験条件](https://github.com/lagmajin/raytracing-research/blob/1bbc296/docs/aesthetic/grey-room.md#static-visibility-reuse-and-screen-guided-reflection)

## 間接光の平均を使い回すと標本数はどうなるか

拡散面で最初の8パスの間接光を平均し、16パスのうち後半の4回をその値で置き換えると、条件を満たした画素では間接光の追跡を最大25%省ける。直接光は毎回求める。独立で同じ分散の標本を仮定し、再利用する回を固定すると、最初の8個の重みは各1.5/16、後の新しい4個は各1/16。重みの二乗和の逆数で測る有効標本数は 256/(8×1.5²+4) ≈ 11.6。16回ぶんの見かけの分散で収束を判定すると、信頼度を過大評価するおそれがある。明るさで再利用を選ぶ実装では選択による偏りもあり、この試算はそのまま当てはまらない。

RTX 4070 Ti、フルHD、DXR、各4回の中央値。影の候補表と深度階層も併用し、ある部屋では735.29 → 659.36 ms、寝室では699.53 → 706.70 ms。間接光の履歴に約31.64 MiBを追加した。影と深度の単独試験は元画像と一致し、間接光の再利用だけで併用時の画像差が再現した。寝室の表示RMSEは高標本参照に対して6.259から6.311へ増えた。時間の振れがあり、各機能単独の速度への寄与は未確定。[測定条件](https://github.com/lagmajin/raytracing-research/blob/7b452d9/docs/aesthetic/grey-room.md#hybrid-indirect-cache-sparse-shadow-map-and-three-level-depth)

## 頂点の配置だけで二次レイは速くなるか

頂点を共有しない三角形で、ラスタ用頂点160バイトを3個、位置を重複保持した三角形情報96バイトを1個使うと576バイトになる。レイ専用なら位置・法線・UVだけをFP32で保持して32バイトにできる。三角形側の位置も省くと合計は3×32＋48＝144バイトで75%減る。位置を取り直す処理は増え、AS構築とシェーダーの両方で頂点間隔を合わせる必要がある。

[RTX 4070 TiのVulkan室内試験](https://github.com/lagmajin/raytracing-research/blob/40c539d/docs/secondary-room.md) で浴室4 sppのGPU中央値は変更前の2回が5.87、5.90 ms、変更後5.55 ms。線形RGBは一致した。台所32 sppでは変更前198.61〜206.12 msの範囲に変更後200.95 msが入った。確保量の減少率をそのまま時間や転送量に当てはめられない。

三角形の空き領域で材質を分類し、最後の鏡やガラスで材質読出を省く追加判定も試した。浴室32 sppの交互測定は約1%悪化。判定費用と省ける頻度も測りたい。法線が三頂点ともビット一致する場合に幾何法線を使って同じ補間式を評価する案も、画像ハッシュが変わったため保留した。丸め順の影響かどうかは未確認。
