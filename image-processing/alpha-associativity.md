# 透明レイヤーは先にまとめてよいか

線形空間の乗算済み色 C と透過率 t=1−α を使うと、overは (C,t) over (D,u)=(C+tD,tu)。3層ではどちらの結合順も (C₁+t₁C₂+t₁t₂C₃,t₁t₂t₃) となり実数上は結合的。重ねる順序は交換できない。

背景2層を4回使う場合、背景の合成は4回→1回、3回・75%減。ただし保存・読み出し費が必要でGPU時間は未測定。float64の10000組では結合順の最大差2.220e−16。非乗算RGBを誤って同じ式に渡すと、赤1・α0.25の前景では赤成分が0.75過大になった。途中の色変換や丸めにも注意する。[Porter and Duff (1984)](https://keithp.com/~keithp/porterduff/p253-porter.pdf)、[透明画像の縮小](supersample.md)参照。

## フィルタ前後でαの乗算を交換できるか

2画素の線形RGBを平均する場合、乗算後平均と平均後乗算の差は (α₁−α₂)(C₁−C₂)/4。αまたは色が一定なら等しいが、一般には等しくない。不透明な赤と透明な青では、乗算後平均は赤0.5・青0、別々に平均して乗算すると赤0.25・青0.25となり、透明画素の隠れた色が混入する。条件付きで2回の乗算を1回にできるが、GPU性能は未測定。[GPU Gems 2 (2005)](https://developer.nvidia.com/gpugems/gpugems2/part-iii-high-quality-rendering/chapter-25-gpu-image-processing-apples-motion) はフィルタ時の乗算済みαを解説する。
