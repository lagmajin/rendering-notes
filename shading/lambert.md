[目次](../README.md) / シェーディング

# 拡散反射で、なぜ π で割る？

理想拡散面は、どの出射方向にも同じ放射輝度 $L_o$ を返す。半球全体に出る単位面積あたりのパワーは、投影面積の重みを入れて足す。

$$
\int_0^{2\pi}\int_0^{\pi/2} L_o\cos\theta\sin\theta\,d\theta\,d\phi = \pi L_o
$$

入ってきた[放射照度](../optics/radiometry.md)のうち割合 $\rho$ を反射するなら、$\pi L_o=\rho E$。したがって BRDF は $\rho/\pi$ になる。

**暗算チェック**　半球の全方向から放射輝度 1 の光を当てると $E=\pi$。反射率 0.8 なら出射放射輝度は 0.8 に戻る。線形値で確認する。

---

参考　[Physically Based Rendering 第4版 §9.2](https://pbr-book.org/4ed/contents)
