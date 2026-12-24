# 周期位相は三角関数の前に剰余へ縮約できるか

## 問い

周期積分で `cos(2πkj/N)` を計算するとき、角度を大きいまま三角関数へ渡すより、整数剰余で一周期へ縮約すると FP32 誤差を減らせるか。精度改善が GPU dispatch 時間にどの程度響くかも見る。

## 数学上の等価性

`kj=qN+r` (`0≤r<N`) と分けると、

```text
cos(2πkj/N) = cos(2πq + 2πr/N) = cos(2πr/N).
```

これは整数周期による恒等式で、剰余縮約は近似ではない。浮動小数点では、左辺の大きい位相を作ってから `cos` に渡す経路と、右辺の範囲の小さい位相を作る経路で丸め・argument reduction の負担が変わる。

## 測定

周期台形則の和を `N=32,128,512,2048`, `k=N−1` で計算した。積分値は0で、実数上の N 点和も帯域内モードなので0になる。

NumPy CPU の FP32 経路では N=2048 で direct 位相の絶対平均 `5.376e−5`、整数剰余後は `2.558e−8` だった。RTX 4070 Ti 上の DXC `cs_6_0 -O3` compute shader では同じ条件で `1.034e−4` と `3.759e−8`、約2,752倍の差が出た。

GPU測定は同じ PSO の method 分岐を使い、4096周期列を一dispatchで評価。GPU timestamp の31組AB/BAを順序交替し、プロセスを11回実行した。N=2048の dispatch 中央値は direct 59.392 μs、modular 60.416 μs、ペア比の中央値1.054 (Q1=1.000, Q3=1.153)。この測定では整数剰余側の小さな追加コストは判別できない。低Nの時間は数μsに近く、timestampの刻みも影響する。

同じ shader で `k=N=512` にすると direct 0.9999999、modular 1.0000000だった。積分0に対する aliasing は残る。位相縮約は評価の丸め誤差を改善するが、サンプル数より高い周波数を検出・除去しない。

## 適用上の注意

- GPU値はこのRTX 4070 Ti、DXC/SM6.0、HLSL `cos` と指定の角度式に限る。別GPUの三角関数とコンパイラ最適化は未測定。
- `K*j` を整数剰余にするには積が整数型に収まる必要がある。32-bit積があふれる範囲では64-bit計算または安全な modular multiplication が要る。
- 剰余縮約で誤差が下がったことと高速化は別の観測。今回のGPU時間分布は1付近をまたぎ、性能差の結論は保留する。

再現用のHLSL、D3D12 harness、PowerShell手順は [provable-skips実験127](https://github.com/lagmajin/provable-skips/tree/main/experiments/quadrature/127-fp32-phase) にある。
