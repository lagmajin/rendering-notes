[目次](../README.md) / 光輸送

# 画面の一部だけ描くと、何を節約できる？

## 前提

調整中に画面の一部だけ再描画したい。領域を新しい小さな画像として扱うと、画角のアスペクト比や画素座標まで変わり、全画面と同じカメラ標本にならない場合がある。

## レイ数

幅 $W$、高さ $H$、サンプル数 $S$ の全画面で primary ray を1標本につき1本飛ばすなら、primary-ray 数は $WHS$。幅 $w$、高さ $h$ の矩形の内側だけをサンプルすると、$whS$ 本になり、$(WH-wh)S$ 本を省く。

ROI の標本を全画面と対応させるには、元画像の幅・高さで画素のカメラ方向とアスペクト比を計算し、乱数 seed も元画像の画素座標から決める。これならROI内の値は同設定の全画面レンダーと一致し、外側の画素は未描画として扱える。ROIを小さな独立画像として再射影したり、seedをROI内の連番で振り直すとこの一致は保てない。

この式は primary-ray 数だけを数える。BVH構築、全解像度の出力バッファ確保、タスク列挙、画像書き出しなどは残りうる。したがってレイ数の削減率をそのまま処理時間の高速化率とは呼べない。全画面寸法の black-filled 出力を維持すれば下流の画素座標は変わらないが、書き出す画素数とメモリは減らない。

CPUの交互paired測定では、256×256、24 spp、depth 5、worker 1、Cornellの小シーンを使い、128×128 region（画面の25%）をseed 1201〜1205で比較した。JSONの`render_ms`中央値は全画面1829.02 ms、region 516.709 msで、中央値の比は3.54倍、5組の全画面/region比の中央値は3.43倍。primary ray数は1,572,864から393,216へ正確に4分の1になった。プロセス起動、scene parse、画像書出しを含む外部wall timeの中央値は1843.807 ms対532.692 ms（3.46倍）。8 primitiveのこの小シーンでは`build_ms`が0.014〜0.028 msだったため、大規模シーンの構築費を代表しない。画像の全解像度確保と出力は残り、setup費用が大きい場合はend-to-endの改善率が縮む。これはCPUの一条件の測定で、DXR性能には外挿しない。

同じ全画面座標の約束はCPU/DXRの両方へ適用でき、矩形外の標本を省きつつ画像canvasは維持できる。DXRのprobe 7では矩形外のprimitive/material IDをmissにし、denoise guideをゼロ出力にする。最初のDXR版では、同じdispatch group定数を使うLight Mix、environment NEE、temporal、wavefront、spectral、特殊raygen等の組み合わせを拒否する。

Redshift のコマンドラインにも crop offset と crop size を指定する選択肢がある。[公式資料](https://help.maxon.net/r3d/maya/en-us/Content/html/The%2BredshiftCmdLine%2Btool.html)。矩形を処理する意味は同じでも、最終ファイルを full-frame にするか cropped data window にするかは出力形式・合成工程の契約として別に決める。CPU/DXR実装の条件と制約は[研究リポジトリの記録](https://github.com/lagmajin/raytracing-research/blob/6e7ca88/docs/render-region.md)にまとめた。
