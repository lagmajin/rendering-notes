[目次](../README.md) / シェーディング

# 同じ HLSL を D3D12 と Vulkan で動かすとき、何がずれる？

**疑問**　ひとつの HLSL を DXC で DXIL（Direct3D 12）と SPIR-V（Vulkan）へ分けてコンパイルし、同じ絵になるか確かめたい。式が同じでも、バッファの並び・記述子・スワップチェーンの同期でずれる。

**前提**　DXC は HLSL を両方のターゲットへ出力できる。D3D12 は DX レイアウト、Vulkan は SPIR-V の std430 を使う。C++ 側は同じ構造体を共有する。

## 構造化バッファの並び

`vec3`（HLSL の `float3`）を配列や構造体のメンバにすると、std430 では 16 バイト境界に置かれる。C++ 側で 12 バイトのつもりで書くと、要素ごとにずれる。

| データ | 危ない形 | そろえた形 |
|---|---|---|
| BVH ノード | `float3 min; uint left; float3 max; uint count;`（32 B のつもり） | `float4 min; float4 max; uint4 meta;`（48 B） |
| 三角形の添字 | `uint3`（12 B のつもり） | `uint` を平坦に並べ、`3 * t + k` で引く |
| 頂点・法線 | `float3` の配列 | `float4` の配列（`w` は未使用） |

`float4` と `uint4` だけにすると、DX レイアウトと std430 の両方で同じ 16 バイト間隔になる。BVH の葉は `meta.x = 先頭三角形`、`meta.y = 個数`、内部節点は `meta.x = 左の子`、右は `左 + 1` と決めておくと、探索側は配列 1 本で済む。

## HLSL の記述子の違い

- `RWTexture2D` と `cbuffer` は、Vulkan では `[[vk::binding(n, set)]]` を付けると位置が確定する。DXIL 側では属性ごと消す（`#ifdef VULKAN` で切り替える）。
- `Texture2D` + `SamplerState` は、Vulkan では別々の記述子になる。1 つの combined image sampler にしたいときは、両方に `[[vk::combinedImageSampler]]` を付ける（Vulkan 用のシェーダーを分けるのが簡単）。

## スワップチェーンのセマフォ

Vulkan で「描画完了」を知らせるセマフォをフレーム番号ごとに使い回すと、Present がまだ待っているセマフォを次のフレームが再び signal してしまう。バリデーションは次のように言う。

> pSignalSemaphores[0] is being signaled ... but it may still be in use by VkSwapchainKHR ... Swapchain image 0 was presented but was not re-acquired

対策は、Present 用のセマフォを**スワップチェーン画像ごと**に持つこと（取得した `imageIndex` で引く）。画像取得用のセマフォはフレーム内で待たれるので、フレーム数分の使い回しでよい。

## 確かめ方

同じフレーム定数で両バックエンドを 3 フレーム描き、BMP を読み戻して比べた。

- 明るい画素の外接矩形：D3D12 と Vulkan で `(446,168)-(842,558)` と一致
- 平均輝度：22.87 と 22.88
- チャンネルごとの平均絶対差：0.006 / 255

フレームを跨いだ資源の再利用は、[フレームごとに分けるもの](frame-in-flight.md) にまとめた。

グレインは画素ごとのハッシュなので、フレーム番号と解像度を同じにすれば両者で一致する。ずれが残るなら、まずバッファの並びと記述子の割り当てを疑う。

## フルスクリーン三角形の上下

Vulkan は NDC の y が下向きなので、Direct3D 用の `uv * float2(2, -2) + float2(-1, 1)` をそのまま使うと上下が反転する。Vulkan では `uv * float2(2, 2) + float2(-1, -1)` にする。

ストレージイメージを直接読み戻して比較していたときは気づかず、スワップチェーンを読み戻して初めて発覚した。反転したままの平均差は 6.526、反転を直すと 0.006 になった。最終画像を検証しないと、提示経路だけの反転を見逃す。

## UVのテクセル中心と整数画素index

フルスクリーンパスの補間UVは画素中心で `(x+0.5)/width` になる。テクスチャを読むときはこのUVをそのまま使う。一方、CPU参照のように整数画素index `x=0,1,...` で解析ノイズや画面座標代理深度を評価するなら、座標変換は `pixel = uv * outputSize - 0.5`。混ぜるとノイズ位相と深度の画面境界に半画素ずれが入る。出力UVで参照画像をサンプルする座標系と、手続き関数へ渡すindex座標を別々に決め、固定フレーム差分で確認する。半解像度ターゲットの各画素中心は元画像座標で0.5, 2.5, ... に対応するため、低解像度fieldを比較する際も同じ中心規則が必要になる。

## 材質アトラスに色の線が出る理由

色・発光・法線などを縦横2分割した同じテクスチャに入れるとき、全幅 W の区画の幅は W/2。区画内 UV の端から半テクセル離すには 1/W だけ内側に寄せてから UV を半分にする。固定値 0.001 は W=512 では 0.256 テクセルしか離れず、線形補間で隣の区画を最大 24.4% 混ぜてしまう。意図しない発光はわずかな混入でも目立つ。

これは単一レベルで境界が揃った場合の計算。アップロード前に全体を縮小して端の色が既に混ざった場合、半テクセルの保護だけでは消えない。さらに1テクセル避けると読み取り回数は同じだが端の模様が伸びる。繰り返しの継ぎ目まで正確にするなら区画別に縮小し、反対端の色で余白を埋める。ミップごとの余白やメモリは別途必要。

## 共通RHIの初期化と実行時機能

NRIのようなRHIは、APIごとに異なる初期化やコマンド送信を共通の形で扱う土台になる。ただし、ビルド時にAPI向けコードが用意されていることと、選択したGPUが個別機能を実行できることは別の判定である。NRI Samples は `--api=D3D12` / `--api=VULKAN` でAPIを選べ、未対応機能の試験を `SKIP` として報告する。

そのため起動時には選択APIとアダプターを記録し、必要機能をデバイス作成後に個別に問い合わせる。たとえばレイトレ対応全体と inline ray query を一つの真偽値にまとめない。未対応時は明示的に拒否または `SKIP` とし、別APIへの自動切替え結果と混同しない。これはNRIの機能を使う場合にも、独自のAPI初期化を共通化する場合にも使える設計上の注意点である。

## 参考

- [cgltf](https://github.com/jkuhlmann/cgltf)（GLB の読み込み）
- [Vulkan Guide: swapchain semaphore reuse](https://docs.vulkan.org/guide/latest/swapchain_semaphore_reuse.html)
- [DXC](https://github.com/microsoft/DirectXShaderCompiler)（HLSL → DXIL / SPIR-V）
- [NRI v192 release](https://github.com/NVIDIA-RTX/NRI/releases/tag/v192)（D3D12 Agility SDK互換、Vulkan instance creation chainなど）
- [NRISamples README](https://github.com/NVIDIA-RTX/NRISamples/blob/main/README.md)（API選択、未対応機能のSKIP、レイトレ例）
