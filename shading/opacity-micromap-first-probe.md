[目次](../README.md) / シェーディング

# 透明な三角形の細部を、レイごとの AnyHit なしで判定できる？

**疑問**　葉や薄い布のアルファカットアウトは、レイが三角形に当たるたび AnyHit でテクスチャを読む。透明部分の交差を探索の途中で除外できれば、そのシェーダー呼び出しを省ける。

**仕組み**　DXR 1.2 の opacity micromap（OMM）は、三角形を一様なマイクロ三角形へ分け、各セルを透明または不透明に分類する。2状態形式には1マイクロ三角形あたり1 bitを使い、透明セルはヒットを無視、不透明セルはヒットとして確定する。三角形の重心座標からセルを参照するため、UV画像そのものを持つ仕組みではない。アルファ画像から OMM を作る処理は別途必要になる。

## 最小の D3D12 検証を設計する

level 1 の4セルに透明と不透明を割り当て、境界を避けたレイを各領域へ投げる。GPUの結果を重心座標から独立に求めたCPUの分類と照合する。セルの順序は仕様の符号化順に従う。

レベル N のセル数は 4^N。2状態形式の生の状態ビットは 4^N bit で、例えば level 3 は64 bitとなる。配列の配置やドライバー内部の格納量はこの値から決まらない。AnyHitとの比較には同じカットアウトとレイ集合を使い、構築時間、走査時間、メモリを別々に測る。

## 注意点

- 入力状態の順序は三角形の重心空間上の空間充填曲線に沿う。UVの行優先ビット列をそのまま入れる形式ではない。
- OMM入力データは128 B境界で、入力バッファと descriptor は `NON_PIXEL_SHADER_RESOURCE`、完成配列は `RAYTRACING_ACCELERATION_STRUCTURE` 状態で使う。
- OMMを使うことをRayQueryの機能フラグで宣言する必要がある。宣言なしにOMMへ遭遇する動作は未定義。
- 2状態マップは不透明・透明だけで判定できる部分に向く。判定を残したい領域は4状態の unknown と AnyHit を組み合わせる。
- ここで使った1 bit/セルは形式上の符号量であり、実際のGPUメモリ削減量や性能比ではない。

参照: [Microsoft DirectX Raytracing Functional Spec: Opacity micromaps](https://microsoft.github.io/DirectX-Specs/d3d/Raytracing.html#opacity-micromaps)、[Opacity micromap encoding](https://microsoft.github.io/DirectX-Specs/d3d/Raytracing.html#opacity-micromap-encoding)。
