[目次](../README.md) / 物理計算

# 流体の壁で、隣のセルをゼロにしても水が通るのはなぜ？

静止した不透過の壁を、流体セルと仮想セルの境目に置く。速度をポテンシャルの勾配 $\mathbf{u}=\nabla\phi$ で表すとき、壁を横切る流れを止めたい。どの値をゼロにすればよいだろう。

## 物理的な条件

壁に垂直な速度がゼロになる条件は $\mathbf{u}\cdot\mathbf{n}=\partial\phi/\partial n=0$。壁に沿った速度はこの条件だけでは決まらない。

## セル中心から壁面の速度を求める

流体側の値を $\phi_F$、壁の反対側に置く仮想セルの値を $\phi_G$、中心間距離を $\Delta x$ とする。壁に向かう速度を面の両側で差分近似すると

$$
u_n \simeq \frac{\phi_G-\phi_F}{\Delta x}.
$$

例えば $\phi_F=2\,\mathrm{m^2/s}$、$\Delta x=0.5\,\mathrm{m}$ とする。$\phi_G=0$ と置くと $u_n=-4\,\mathrm{m/s}$。壁から流体側に流れが出てしまう。$\phi_G=\phi_F$ とコピーすれば差はゼロになる。

**確認方法**　全セルのポテンシャルに同じ定数を足しても、速度はどこでも変わらないはずだ。壁際だけ変わるなら、仮想セルの作り方を調べるとよい。

このコピー則は格子面に一致する静止壁の例。動く壁では壁と流体の法線速度を一致させる。斜面を階段状の格子面で近似すると、各面の流束がゼロでも反射方向に誤差が残り得る。

参考　[MIT Marine Hydrodynamics, Kinematic Boundary Condition](https://web.mit.edu/fluids-modules/www/potential_flows/LecturesHTML/lec1011/node6.html)

関連　[海底近くの水粒子の軌道](wave-orbits.md)・[圧力反復の初期値](pressure.md)
