[目次](../README.md) / シェーディング

# 透明な三角形の細部を、レイごとの AnyHit なしで判定できる？

**疑問**　葉や薄い布のアルファカットアウトは、レイが三角形に当たるたび AnyHit でテクスチャを読む。透明部分の交差を探索の途中で除外できれば、そのシェーダー呼び出しを省ける。

**仕組み**　DXR 1.2 の opacity micromap（OMM）は、三角形を一様なマイクロ三角形へ分け、各セルを透明または不透明に分類する。2状態形式には1マイクロ三角形あたり1 bitを使い、透明セルはヒットを無視、不透明セルはヒットとして確定する。三角形の重心座標からセルを参照するため、UV画像そのものを持つ仕組みではない。アルファ画像から OMM を作る処理は別途必要になる。

## 最小の D3D12 検証

Windows SDK の DXR 1.2 APIで、level 1（4マイクロ三角形）の OMM 配列を作り、単一三角形を含む BLAS へリンクした。2状態のビット列 `0x05` と8本のレイを使い、RayQuery が返すヒットをCPUの期待値と比較した。

| 項目 | 結果 |
|---|---:|
| OMM 配列の事前見積り | 640 B |
| BLAS の事前見積り | 3,328 B |
| レイ照会 | 8本 |
| ヒット / 透過 | 4本 / 4本 |
| 重心座標から独立算出したCPUマスクとの一致 | 一致 |

これは RTX 4070 Ti、Agility SDK 1.722 preview、DXC 1.10.2605.37-preview での小さなAPI検査であり、OMMが AnyHit より速いという測定ではない。CPUはレイ位置を重心座標へ変換し、level 1の4領域を分類して `0x05` の対応bitを選んだ。GPU出力から期待値を作らずに比較している。既存の研究シーンにはアルファカットアウト経路がなく、レンダラー統合も行っていない。OMM生成時間、配列の実使用量、広い subdivision、AnyHit と同条件の時間比較、画質差は未検証。

## 注意点

- 入力状態の順序は三角形の重心空間上の空間充填曲線に沿う。UVの行優先ビット列をそのまま入れる形式ではない。
- OMM入力データは128 B境界で、入力バッファと descriptor は `NON_PIXEL_SHADER_RESOURCE`、完成配列は `RAYTRACING_ACCELERATION_STRUCTURE` 状態で使う。
- OMMを使うことをRayQueryの機能フラグで宣言する必要がある。宣言なしにOMMへ遭遇する動作は未定義。
- 2状態マップは不透明・透明だけで判定できる部分に向く。判定を残したい領域は4状態の unknown と AnyHit を組み合わせる。
- ここで使った1 bit/セルは形式上の符号量であり、実際のGPUメモリ削減量や性能比ではない。

参照: [Microsoft DirectX Raytracing Functional Spec: Opacity micromaps](https://microsoft.github.io/DirectX-Specs/d3d/Raytracing.html#opacity-micromaps)、[Opacity micromap encoding](https://microsoft.github.io/DirectX-Specs/d3d/Raytracing.html#opacity-micromap-encoding)。
