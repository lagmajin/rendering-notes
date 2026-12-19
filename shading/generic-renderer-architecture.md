[目次](../README.md) / シェーディング

# シェーダーにシーンを直書きせず、Houdini/Blender クラスの CG を扱うには？

28/30 は夕景の形状/マテリアル/光をシェーダーに直書きし、27 はヘッドランド固有の
BSDF/媒質を持つ。汎用レンダラにするには、何をデータに逃がし、どこを
GPU の固定機能/パスに残すかを整理する。ShaderLab の
`docs/generic-renderer.md` と `scenes/still_life.json`、`tools/validate_scene.ps1`
を例にする。

## 前提

シーンレイヤ（アセット/シーングラフ/変換/アニメーション/メッシュ/材質/ライト/
カメラ/ボリューム）と、レンダレイヤ（交差、BSDF、光サンプリング、積分、
ボリューム輸送、後処理）を分ける。単位（m/Y-up）、色空間（linear/sRGB）、
座標/規約、サンプリングのシードをシーン/エンジンで明示する。レンダラは
DX12/Vulkan の両方で同じシーンバッファを受け取り、オフライン高 spp と
リアルタイム低 spp を切り替える。

## 観察

- まず効くのはコードより**スキーマとバリデータ**。`scenes/still_life.json` は
  camera/environment/materials/objects(sphere/box/plane/mesh)/lights(sun/point/
  ambient/area)/volume(height_fog/uniform/texture)/animation を表現し、
  参照の欠落や範囲外の値、未対応機能（mesh/area/uniform/texture）を警告/エラーで
  分ける。バリデータは `tools/validate_scene.ps1` で、JSON の構文と必須項目、
  材質/ライト/ボリュームの参照を検査する。
- 既存の再利用候補は明確: 27 の DXR 1.1 インライン ray query/BLAS/TLAS/オフライン
  パストレース、30 のソフトウェアパストレース（BSDF/サンプリング/RR/高さフォグ）、
  `shaders/lib/` の物理カメラ/大気/ボリューム/ブルーム/ポスト。27 の
  水/泡/岩 BSDF と 28/30 の直書き形状は、汎用 BSDF/光/ボリュームに分解する対象。
- 実装順は「スキーマ/バリデータ/ローダ + プリミティブ/三角形のソフトウェア
  パストレース（総当たり）→ BVH/インスタンシング/テクスチャ/メッシュ取り込み →
  DXR/面積ライト/光経路のボリューム/多重散乱 → リアルタイム/デノイズ/時間蓄積
  → Houdini/Blender のエクスポート/シミュレーション連携」。最初の段階で
  コード生成でシェーダーに埋めるのはプロトタイプのみで、本番はシーンバッファ
  （/BVH/SSBO）を使う方がホットリロード/動的シーン/インスタンシングに強い。
- 31_generic_path.hlsl は scene_generated.hlsl（gen_scene.ps1 が
  still_life.json から生成）を読み、sphere/box/plane + PBR + sun/point/ambient +
  atmosphere + height fog のパストレース。DX12/Vulkan の 1103×641 は平均 0.532、
  8 超 0.25%、最大 133。点光は inverse-square、ambient は一定の拡散項、太陽は
  4 標本の円盤 NEE + フォグ transmittance。生成グローバルは DXC の
  「Initializer of external global will be ignored」を避けるため static にした。

## 研究の重心と実験

このリポジトリの中核は 4 本柱: シェーディング（PBR/BSDF、サンプリング/MIS、複数バウンス/多重散乱）、ボリューム（媒質、デルタ/ヌル、in-scatter/transmittance、カメラ/光経路、多重散乱）、レイトレーシング（パストレース、DXR/ソフトウェア、BVH、適応/デノイズ）、物理カメラ（薄レンズ/DOF、焦点/絞り/EV100/シャッター、FOV/フォーマット）。汎用シーン/アセットは基盤、砂/ヘッドランドはデータソース/ユースケース。

実験の例: (1) 物理カメラの校正ターゲットで DOF/露出/EV100/FOV/シャッターを再現、(2) BSDF/光のサンプリングと MIS の収束・エネルギー/色、(3) ボリュームのステップ/アルベド/位相を解析/数値 transmittance と比較、(4) spp 収束と DX12/Vulkan パリティ/決定性/性能、(5) `scenes/still_life.json` のローダ+汎用パストレース（プリミティブ/三角形→BVH/メッシュ）。28/30 は物理カメラ/大気/フォグ/パスの参照、27 は DXR の参照。30 は高さフォグのカメラ in-scatter/光・バウンス transmittance までで、光経路の in-scatter/多重散乱、面積ライト、メッシュ/UV/テクスチャ、デノイズ/時間蓄積は未実装。

## MaterialX と Filament はどこで参照するか

汎用レンダラの材質・リアルタイム層は、既存のオープンな実装から仕様を借りられる。
ただし役割を分けないと、中核のパストレース/ボリューム/物理カメラの設計まで
引っ張られる。

- **MaterialX = 材質データとシェーディングモデルの仕様**。JSON の材質に
  `materialx` 参照を足し、`surfacematerial` → `surfaceshader` を辿って
  `standard_surface` / `open_pbr_surface` / `gltf_pbr` の定数を
  `albedo`/`metal`/`rough`/`emission` へ写す小さな importer から始められる。
  `standard_surface` は `base * base_color`、金属度 `metalness`、粗さ
  `specular_roughness`、発光 `emission * emission_color`。`open_pbr_surface` は
  `base_weight * base_color`、`base_metalness`、`specular_roughness`、
  `emission_luminance * emission_color`。表せない入力（IOR、transmission、
  coat、sheen）は黙って捨てず警告にする。ノードグラフは定数評価のサブセット
  （constant/input/output、multiply/add/mix/clamp/convert）なら XML の探索だけで
  実装できる。標準のコード生成は GLSL/OSL/MDL 向けなので、HLSL は自前になる。
  定数評価の結果がインライン JSON と同じ生成コード・同じレンダ画像になれば、
  変換の回帰テストにできる。
- **Filament = リアルタイム描画とマテリアルコンパイルの仕様**。GLSL 系
  バックエンド中心で D3D12 は対象外なので、エンジンごとではなく規約を借りる。
  すぐ揃えられるのは、誘電体 F0 を `0.16 * reflectance^2` とする規約
  （reflectance=0.5 で 0.04）と、知覚的な roughness を内部で
  `alpha = roughness^2` にすること。GGX の `a = roughness^2` を使う実装は
  後者と一致する。`.mat` のテンプレート＋定数＋バリアント特化は、HLSL の
  マテリアルテンプレート/パーミュテーションの設計参考になる。フレームグラフ、
  クラスタライト、影、トーンマップ、TAA/SSAO はリアルタイム段階で効く。
- どちらも**パストレースの積分、多重散乱ボリューム、薄レンズカメラ**の
  参照にはならない。そこは既存の経路追跡実装と文献側に残す。ライセンスは
  両方 Apache-2.0 系で、流用時は出典を明記する。
- その他の候補は用途で分ける。アセット取り込みは cgltf（MIT）と meshoptimizer
  （MIT）、BVH は tinybvh（MIT）か Embree（Apache-2.0）、BSDF/ボリューム/
  薄レンズカメラのオラクルは pbrt-v4（Apache-2.0）と Mitsuba 3（BSD-3）、
  リアルタイムのデノイズ/ダウンサンプルは HLSL の FidelityFX Denoiser/SPD
  （MIT）、DXR の構成参照は Falcor（BSD-3）、ボリュームデータは OpenVDB
  （Apache-2.0）、HDR/色は OpenEXR と OpenColorIO（BSD-3）、オフラインの
  デノイズは Open Image Denoise（Apache-2.0）。産業向けレンダラの設計参照は
  MoonRay（Apache-2.0）と LuxCore（Apache-2.0、旧版は GPL 系の時期あり）、
  大気は Bruneton Atmospheric Scattering（BSD-3-Clause）と
  UnrealEngineSkyAtmosphere/Hillaire（MIT）。NRD/RTXGI/RTXDI は HLSL の
  参考になるが NVIDIA RTX SDK ライセンスで、OSI ライセンスではないため
  再配布条件を確認してから使う。エンジンごとの取り込み（Filament、Diligent、
  bgfx、Falcor）は最小ハーネスと HLSL/DXC の制約と重複するので、仕様と
  シェーダー断片を借りるに留める。
- ライセンス運用の原則: 他レンダラを**別プロセスの検証オラクル**として動かすのが
  最も安全で、コードを移植する場合は MIT/BSD の著作権表示、Apache-2.0 の
  LICENSE/NOTICE と変更告知を同梱する。Mitsuba 3 は BSD-3 本文＋enhancement
  条項なので原文同梱、Hillaire はコードが MIT でもブログ/論文の図表は別扱い。
  GPL 系と NVIDIA RTX SDK は出力比較・設計参照に留める。

## メッシュの取り込みはどこから始めるか

プリミティブ（球/箱/平面）だけの汎用パストレースにメッシュを足すなら、まず
JSON `.gltf` のサブセットをリーダーで解いてワールド空間の三角形配列へ展開し、
総当たりの Möller–Trumbore 交差と重心補間法線で描くのが小さい。シーン JSON の
`mesh` オブジェクトは `asset` で `.gltf` を参照し、材質はシーン側で指定する。

- glTF 側で見るのは、external `.bin` と base64 data URI のバッファ、bufferView の
  byteOffset/byteStride、accessor の componentType/type/count、scene/nodes の
  階層、node の matrix（列優先）または TRS（クォータニオン回転）、mode=4 の
  TRIANGLES、POSITION/NORMAL/indices。法線は逆転置行列で変換し、NORMAL が
  無ければ面法線を全頂点へ入れる。Winding は (p1-p0)×(p2-p0) が法線と一致する
  CCW を前提にする。
- ジェネレータは `GenTriangle { p0,p1,p2,n0,n1,n2,material }` の配列と
  `GEN_TRIANGLE_COUNT` を出し、三角形が 0 本でも配列長 1 のダミーを置くと
  HLSL の静的配列宣言が通る。ヒットした三角形は `object` ではなく
  `material` だけを持たせると、材質取得が配列外参照にならない。
- 同じ形状の箱プリミティブと TRS 付き立方体 glTF を同じシーンで撮り比べると、
  480×300 相当で最大差 3/255、平均 0.02/255 に収まる。差は交差式と法線補間の
  丸めによるもので、形状・材質の対応が取れているかの回帰テストに使える。
- 未対応は `.glb`、スパースアクセサ、スキニング、アニメーション、UV/テクスチャ、
  glTF マテリアルの自動取り込み。三角形を増やす前に BVH が必要になる。

## 三角形メッシュの BVH と GPU バッファ化

シーン生成器側で三角形を重心ソートの median split で並べ替え、葉を最大4三角形に
した二分 BVH を配列として出力し、シェーダーでは AABB のスラブテストと固定長
スタック（64）の反復走査で近い交差を探すのが小さい。

- HLSL の `static` 初期化付き配列は DXIL のグローバル定数データとして埋め込まれる。
  この時、**シェーダー全体の静的データが約 64 KB を超えるとエラーにならず
  データが壊れる**（D3D12 で 640 三角形の球メッシュ+BVH が総当たり版と大きく
  食い違った）。`GenTriangle` 80 バイト + `GenBvhNode` 48 バイト程度で見積もると、
  合計およそ 480 三角形が上限だった。
- 対策として三角形・BVH を生成器からバイナリ（ヘッダ + 固定長レコード）に書き出し、
  実行時に GPU の `StructuredBuffer`（HLSL の `register(t5)`/`register(t6)`）へ
  アップロードする。定数上限は消え、5120 三角形（`scene_generated.bin` 770 KB）でも
  動作した。
- **レイアウトの落とし穴**: `float3` を含む struct を `StructuredBuffer` 要素にすると、
  DXIL と SPIR-V（DXC の `-spirv`）で `float3` のアラインメント/ストライド解釈が
  ずれる危険がある。要素を `float4`/`int4` だけにし、CPU 側バッファのレコード
  ストライド（例: 三角形 112 バイト、BVH 節点 48 バイト）と一致させて、
  読み込み時に `float4` から論理型へ詰め替えると両バックエンドで同じ結果になる。
- 0 要素の `StructuredBuffer` はバインドできないので、ダミー 1 要素のバッファを
  常に作り、非空時は再作成して SRV/ディスクリプタを更新する。DX12 は SRV を
  ディスクリプタテーブル経由（ルートシグネチャに t5/t6 の追加）、Vulkan は
  binding 5/6 の `STORAGE_BUFFER`（FRAGMENT ステージ）を全フレーム分更新する。
- BVH 走査の AABB 判定は、レイが箱に当たらない場合に大きな値（`1e30`）を返して
  `tNear > best` で枝刈りする。ヒット/ミスのどちらでも `-1` を返して
  `> best` で判定すると、ミスした箱も全部降りてきて総当たりと変わらなくなる。
  子節点は両方 AABB テストして近い方を後入れ（near-to-far）すると、固定長
  スタックでも先に近いヒットで `best` が下がり枝刈りが効く。
- 検証: 1280・5120 三角形の球メッシュで BVH 版と総当たり版が DX12/Vulkan とも
  ピクセル完全一致（1 spp）。パストレースの総当たり版は 1280 三角形でヘッドレス
  撮影が GPU タイムアウト（`DXGI_ERROR_DEVICE_REMOVED`）するため、比較用に
  1 spp・総当たりの一時シェーダーを作って検証した。glTF box 版は従来どおり
  プリミティブ box 版と最大 3/255 の差。
- PowerShell 生成器の注意: `return $array` は配列を展開してパイプラインへ流すため、
  大量のベクトルを返す関数は `return ,$array` で包み、ソートは `Sort-Object` の
  スクリプトブロックではなく `[Array]::Sort($keys, $order)` を使うと高速（数千
  三角形で数十秒 → 1 秒未満）。

## 水と大気の参照 OSS

水面と空を追加するとき、ライセンス確認済み（2026-12-19、MIT / BSD-3-Clause /
Apache-2.0 のみ）の候補。詳細な比較と出典は
[GraphicsLab の参考ライブラリ一覧](https://github.com/lagmajin/GraphicsLab/blob/main/docs/reference-libraries.md)
に置く。

- 水面の機能一覧・最適化は **Ultra-Water**（MIT、three.js/GLSL）が読みやすい。
  4 カスケード Tessendorf FFT、JONSWAP+うねり、ヤコビアン泡、平面反射、
  深度付き屈折+Beer-Lambert、砕波、コースティクス、水中表示まで揃う。
  実装の型を追うなら **Crest**（MIT、HLSL）や **WaterSurfaceRendering**
  （MIT、C++/Vulkan、CPU FFT）を並べる。入門用の小さい実装は
  **gasgiant/FFT-Ocean**（MIT）と **three.js Water**（MIT）。
- 大気は既存の **Bruneton**（BSD-3-Clause、事前計算 LUT）と
  **Hillaire / UnrealEngineSkyAtmosphere**（MIT、透過/多重散乱 LUT）が本命。
  移植用の最小実装は **Fewes/MinimalAtmosphere**（MIT、Rayleigh/Mie 単散乱＋
  オゾン吸収＋惑星影、Unity 固有 API なし）。GPU 事前計算の例は
  **diharaw/bruneton-sky-model**（MIT、compute shader）、数値検証は
  **ebruneton/clear-sky-models**（BSD-3-Clause、8 モデル比較）。
- Unity/WebGL のコードは MIT でも、エンジン同梱アセット・デモ画像・
  Shader Graph に別条件がありうる。HLSL 断片を DXC へ持ち込む場合も元の
  著作権表示を残す。GPL 系はコード流用せず、出力・数式の比較に留める。

## 水とガラスのパストレースで踏んだこと

`GraphicsLab` の汎用パストレース（`31_generic_path.hlsl`）に、海面・ガラスコップ・
水を追加したときの実装メモ。シーンは
[scenes/water_showcase.json](https://github.com/lagmajin/GraphicsLab/blob/main/scenes/water_showcase.json)、
生成器は `tools/make_water_scene.ps1`。

- ガラス/水は滑らかな誘電体として扱う。入射側で `dot(rd, n)` の符号から
  入る/出るを判定し、`eta = n1/n2` で Fresnel 反射率を求め、反射/屈折を
  確率的に選ぶ。屈折では放射輝度を保存し、媒質内の区間だけ
  `exp(-absorption * t)` を掛ける。媒質状態はパスごとに1つ持てば足りる。
- 屈折を繰り返す物体は、**ガラス内壁と水の間に 1〜2 mm の空気層**を入れて
  メッシュを分離すると、`glass -> air -> water -> air -> glass` の出入りが
  交差順で一意になり、媒質状態の切り替えが破綻しにくい。完全に密着させると
  同じ深さの面が並び、入る/出るの解釈が不安定になる。
- 影レイは誘電体を透過扱い（`transmission > 0` のオブジェクトをスキップ）に
  しないと、水やガラス越しの床・海底が真っ暗になる。代わりに集光
  コースティクスは出ないので、フォトンマップ/コースティクスマップは別途。
- 太陽円盤を環境放射に含めるのは、カメラ直接経路と**滑らかな誘電体の反射**だけに
  絞る。ざらついた不透明面の GGX 反射から太陽円盤を引くと、低確率で巨大な
  輝度を引くファイアフライ（画面の白い点）になる。水面のキラキラは
  平滑誘電体反射から太陽円盤を引かせるとノイズが少ない。
- 海面は平面交差 + 複数方向波の法線摂動（波形勾配の和）で十分に見える。
  高周波成分はカメラ距離でフェードさせないと遠景がエイリアスして砂浜のように
  見える。吸収係数を `(0.42, 0.075, 0.035) /m` 程度にすると、4 m 深海底が
  ターコイズに抜ける。低い視線では Fresnel 反射が支配的なので、水色を見せるには
  カメラを下げすぎず、手前の遮蔽物を小さくして見下ろす面積を確保する。
- 露出は `EV100` が大きいほど暗くなる（`scale = 1/(1.2*2^EV100)`）。
  太陽強度 55 程度の夕景では EV 2〜2.6 が目安。太陽高度を 12° 付近まで上げると
  空と海に青が残り、6° 以下だと黄〜橙に寄りやすい。

## 夕景の空気感を作るときに効いた順番

同じ水シーンの「商用レベルに見えない」原因を分解して、安い順に手を入れたときのメモ。

1. **地平線の大気遠近**。有限区間の aerial perspective
   （視線方向の光学深さを区間長で積分し、太陽方向の透過率を掛けて in-scatter）
   を主ヒットに適用すると、海と空の境目の硬い継ぎ目が消える。太陽方向の光学深さは
   地平線付近で `1/max(dir.y, minElevation)` のようにクランプしないと発散するが、
   視線側は実距離で積分する（同じクランプを視線に使うと近景まで白く飛ぶ）。
2. **オゾン吸収 + 簡易多重散乱**。1 回散乱の平面大気だけだと空が単調で、
   地平線の帯が暗い。オゾンは 25 km 中心・半値幅 15 km の三角分布、吸収係数
   `(0.9, 2.6, 0.12)e-6 /m` 程度で夕景の紫が乗る。多重散乱は
   `sigma_s * (weight / 4pi) * T_sun` の等方項を足す近似で十分効果がある。
   足しすぎると空が乳白色になるので、0.3〜0.8 を目安に。
3. **太陽周りのグレア**。太陽円盤そのものではなく、
   `exp(-theta/sigma)` の和（狭い芯 + 広い暈）を環境放射に足すと、
   ブルームなしでも「まぶしさ」が出る。円盤は反射経路でファイアフライ源なので、
   平滑誘電体反射以外では除外し、全体を clamp すると安全。
4. **手続き型の雲層**。平面 1500 m 上で fbm を評価し、太陽方向に 3 点だけ
   影サンプルを取って `exp(-(d1+d2+d3))` で自己陰影を付ける。カバレッジは
   距離で `exp(-t/42000)` を掛けて地平線で薄くする。密度の二乗で縁を立てると
   「もや」ではなく「雲」に見える。
5. **トーンマップ後のグレーディング**。ACES 近似の後に、輝度で
   クール（影）→ウォーム（ハイライト）のスプリットトーンと 1.08 倍の彩度を
   掛けるだけで写真らしさが大きく変わる。

- 誘電体の反射/屈折をぼかすには、界面法線を円錐内でランダムに揺らし
  （`rad = rough * 0.85 * sqrt(u)`）、Fresnel とスネル則は揺らした法線で評価する。
  粗さ付きの水は映り込みが柔らかくなり、太陽グリットの白い点ノイズも減る。
- 水面とガラス壁の接線にはメニスカス（数 mm 立ち上がるリング）をメッシュで
  入れると、水が「切り取った固体」に見えなくなる。プロファイルを
  `y = H * u^2` で与え、法線はプロファイルの接線から作る。
- テクスチャのないプリミティブは、ワールド座標の fbm でアルベドを変調するだけで
  「塗り壁」感が減る。木材は年輪（sin + 低周波ワープ）と細かい筋、
  砂は高周波ノイズ + 広いリップル、石はまだら。材質ごとのフラグ 1 つで足りる。
- コースティクスは Voronoi のエッジ距離 `pow(1 - minD, 8)` を太陽直射に掛ける
  近似で足りる。ただし「誘電体を通ってきた経路が当たった面」にだけ掛けないと
  乾いた床まで濡れて見える。遠距離の海底に掛けるとパターンが画素より細かく
  なってノイズになるので、カメラから数 m に制限する。真の集光（フォトン
  マップ/コースティクスマップ）ではない。
- 泡は 1 つの小さな球メッシュを glTF のノード TRS（並進・一様スケール）違いで
  使い回すと、三角形を増やさずに多数配置できる。誘電体として屈折させると
  水中の明るい点・暗い点として自然に読める。
- UV 付きメッシュと画像テクスチャは、既存の 1 つのテクスチャスロット
  （サンド用アトラス t3）を差し替えるのが一番安い。画像のデコードは
  ツール側（JPG/PNG → RGBA8 raw）で行い、C++ は raw ピクセルを
  `setAtlasTexture` に渡すだけ。GDI+ のメモリは BGRA なので RGBA に
  並べ替える。シェーダー側は `pow(tex, 2.2)` で sRGB を線形化して
  アルベドに掛ける。ベースアルベドは白（または淡いティント）にしないと
  二重に暗くなる。
- メッシュの UV は `TEXCOORD_0` を読み、ヒット時に重心座標
  `(w, u, v)` で補間して `Hit` に持たせる。箱メッシュは面ごとに
  メートル単位の UV を振ると、面の大きさに関係なくタイリング密度が揃う。
- 法線/ラフネスマップも同じ 1 スロットで扱える: アトラスを縦積み
  （0=カラー、1=接空間法線、2=ラフネス）にして、`frac(uv * scale)` で
  レイヤー内に折り返してから `v = (v + layer) / layers` で参照する。
  `frac` を先に掛けないとタイリングが隣のレイヤーに漏れる。
  接線は三角形の UV 微分から `T = normalize((e1 * duv2.y - e2 * duv1.y) / det)`
  で求め、`h.n = normalize(T * nx + cross(n, T) * ny + n * max(nz, 0.05))`。
  法線マップは幾何法線と同じ半球に揃える（裏面で反転）。
- 水の内部散乱は、材質に散乱係数 `sigma_s` を持たせ、媒質内の各区間で
  `sigma_s / sigma_t * (1 - exp(-sigma_t * t)) * L_env` を足す単散乱近似で足りる。
  `L_env` は上空の空放射 + 太陽透過率 × 太陽色の小さい割合で十分。
  経路が媒質に入るたびに繰り返すことで多重散乱を粗く近似できる。
  散乱を入れると水は「色フィルタ」から「光る体積」になり、コップの水が
  暗い帯ではなく淡いティールに見える。散乱係数を上げすぎると牛乳のようになる。

## サブサーフェス散乱はランダムウォークで足りる

- 閉じたメッシュの内部を等方散乱のランダムウォークで辿る: 距離は
  最大チャンネルの `sigma_t` の指数分布から引き、減衰は
  `exp(-sigma_t * t)` をチャンネルごとに掛ける（スペクトルトラッキングの
  簡易版）。各散乱点で環境放射 × アルベドを足し、境界に当たったら外へ出る。
- **レイがプリミティブの内側から始まる場合、表の交点を返さないと境界に
  出られない**。球は `t = -b + sqrt(h)` の側も返す。これを忘れると
  ウォークが常に最大歩数で打ち切られ、平べったい発光に見える。
- 形を出すには 2 つ足す: (1) 表面の拡散応答（direct lighting）を少し、
  (2) 太陽方向の残り厚み `exp(-sigma_t * t_sun)` を透過光に掛ける。
  薄い縁ほど明るくなる、大理石/ワックスの典型的な見え方になる。
- 色は `sigma_t` の大小で決まる: 赤を残したいなら赤の係数を**小さく**する
  （減衰 `exp(-sigma_t)` なので大きいと吸われる）。蝋は `(9, 20, 34)`、
  翡翠は `(20, 7, 14)`、大理石はほぼ中立 `(13, 13, 15)` 程度で試すと良い。
- 6 歩程度でも見た目は出るが、ノイズは多い。spp を増やすか、
  デノイズと組み合わせる前提。

## 影レイを誘電体で屈折させるとコースティクスが出る

- 透過物体を影レイでスキップすると影が消えるだけでなく、コップの下に何も
  落ちない。代わりに影レイを誘電体で**屈折させながら**太陽まで追うと、
  実際の屈折経路で光が届く領域が決まり、コップの影と明るい帯が同時に出る。
  Fresnel はルーレットで反射側を捨てる（コースティクスに寄与しない）。
- 太陽円盤を数点サンプルし、屈折後に円盤へ到達した割合で可視率を出す。
  円盤全体が届く点が最も明るく、上限は直射太陽と同じ。集光倍率
  （フォーカスで直射より明るくなる分）はこの推定では出ないので、
  そこはフォトンマップが必要。
- コストは影レイが誘電体に当たる画素だけ増える。水シーンでは全体で 1〜2 割。

## 残る近似と限界

- このノートとスキーマはレンダラそのものではない。メッシュ取り込み、UV/テクスチャ、
  面積ライト、光経路のボリューム in-scatter/多重散乱、デノイズ/時間蓄積、
  モーションブラーは未実装/計画。プリミティブ/三角形の総当たりは小規模限定。
- JSON/glTF/USD の単位/座標/色空間/ノーマル/テクスチャの規約、Houdini の Z-up/
  Blender の Y-up 変換、頂点/法線/UV/ブレンド/インスタンシングの扱いは、
  importer ごとに1か所で正規化する必要がある。
- 「アーニョルド/カルマ相当」は機能一致ではなく、物理的な光/材質/ボリュームと、
  用途に合うノイズ/速度/精度のバランスとして評価する。DX12/Vulkan の差異、
  spp 収束、決定性、性能/メモリの回帰テストが前提。

## 参考資料

- [ShaderLab: 汎用レンダラのアーキテクチャとスキーマ](../docs/generic-renderer.md) —
  レイヤ、スキーマ例、実装段階、検証/落とし穴。
- [27 の DXR パストレース](../shaders/headland/path.hlsl) — ハードウェア ray query/
  BLAS/TLAS/オフラインの経路追跡の骨子。
- [30 のパストレース](../shaders/examples/30_path_cinematic.hlsl) — ソフトウェア
  パストレースと高さフォグのボリューム輸送の参照。
- [MaterialX](https://materialx.org/) / [OpenPBR](https://openpbr.aswf.io/) —
  材質ノード/シェーディングモデルの仕様。
- [Google Filament](https://github.com/google/filament) —
  リアルタイム PBR のマテリアル規約とレンダラ設計
  （[Material Properties](https://google.github.io/filament/Materials.html)、
  [Filament ドキュメント](https://google.github.io/filament/Filament.md.html)）。