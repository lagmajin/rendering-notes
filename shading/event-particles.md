[目次](../README.md) / シェーディング

# イベントから粉塵や火花を出すとき、乱数は何に結びつける？

衝突や分割のたびに短い粒子を出したい。粒子は数フレーム生きるので、フレームごとに同じ見た目が続く必要がある。

**悪い例**　現在のフレーム番号と経過時間で乱数を引き直すと、粒子の向きが毎フレーム変わり、ちらついて見える。

**良い例**　乱数の種をイベントの識別子（破片IDと発生 tick）に固定し、位置は経過時間から決める。

$$
\mathbf{p}(\tau)=\mathbf{p}_0+\mathbf{u}(\theta)\,\dot{s}\,\tau,\qquad
\text{fade}(\tau)=1-\frac{\tau}{\tau_{\max}}
$$

$\theta$ と $\dot{s}$ は種から 1 回だけ引く。$\tau$ はイベントからの経過 tick。これで粒子は同じ方向へ飛びながら薄くなる。

## 色はどう付ける？

粉塵や火花の基準色は材質から取る（ガラスは青白、木材は琥珀、コンクリートは灰色）。火花は基準色に固定パレットの色を 35% 混ぜると、材質の印象を保ちながら粒ごとに色が揺らぐ。

Pillow の RGB 描画には形状ごとの不透明度がない。暗い背景色へ線形に混ぜる

$$
\mathbf{c}(\tau)=\mathbf{c}_{\text{ink}}+(\mathbf{c}_{\text{spark}}-\mathbf{c}_{\text{ink}})\,\text{fade}(\tau)
$$

ことでフェードを表す。芯の線の外側に幅の広い暗い線を重ねると、発光ではなく縁取りに見えるので順序に注意する。

**例**　破片同士の分割（法線速度 871 px/s）の 2 tick 後、ガラスの火花が 6 本。床への着地（1,111 px/s）でも同じ規則を使う。

## フレーム間隔が一定でないときは？

動画の書き出しは同じ 1 フレームでも進む tick 数が変わる（速い区間は 8、遅い区間は 1）。角度差そのものをしきい値にすると、遅い区間で火花が出ない。

$$
\omega=\frac{|\Delta\theta|}{\Delta t}
$$

角速度で判定し、見た目の強さも $\omega$ から決める。例えば 480 Hz で 4 tick 進み $\Delta\theta=0.03$ rad なら $\omega=3.6$ rad/s。同じ角速度のまま 1 tick に刻まれても $\Delta\theta$ は 1/4 になり、$\omega$ は変わらない。ブラウザは再生フレームの差から、Pillow は前回描画時のタイル角度を保持して $\Delta t$ を求める。

**近似の限界**　色と寿命は映像用の値で、火花の運動や発光量を物理的に解いたものではない。

---

参考　[Destruction の render.py](https://github.com/lagmajin/Destruction/blob/main/render.py) ／ [lab.html](https://github.com/lagmajin/Destruction/blob/main/lab.html)
