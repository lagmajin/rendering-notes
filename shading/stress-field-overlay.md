[目次](../README.md) / シェーディング

# 応力場を板の上に薄く重ねるには？

破砕の計算は、セルごとに「到達した応力波の最大振幅」を持っている。これを再生データに含めれば、分離する前の板のどこが強く揺さぶられたかを色で示せる。

前提は [Destruction](https://github.com/lagmajin/Destruction) の `Impact.arrival`。波の伝播は最小コスト経路で、振幅 $A_i$ は透過損失と距離の減衰を受ける。`arrival[i]` は全ヒットの最大値で、0 は未到達。

## 正規化は固定値か、実行ごとの最大か？

固定スケール（例：$A/2$）だと、弱い衝突（質量12、最大 0.882）はほとんど色が付かず、強い衝突（質量36、最大 2.646）は広い範囲が飽和する。実行ごとの最大で割る

$$
h_i=\frac{A_i}{\max_k A_k}
$$

と、どの質量でも前線の形が読める。ただし色は絶対的な強さではなく、その実行内での相対値になる。

## 描き方

- 不透明度は $0.3\,h_i$、色相は 200°（青緑）から 40°（橙）へ。ガラスやコンクリートの下地色の上に薄く重ねる。
- 分離済みのセルは元の多角形を描かないので、熱色は残存セルだけに出る。
- ブラウザと Pillow の両方で同じ配列を読み、同じ正規化を使う。

**見落としやすい点**　`arrival` は瞬間の応力ではなく、全ヒットの最大値の履歴。時間変化を見たい場合はヒットごとの場を保存する必要がある。また振幅はモデルの無次元量で、実材料の応力ではない。

例：質量36の接触 4 tick 後で最大 2.646、最小 0.825。質量12では最大 0.882。

---

参考　[Destruction の impact.py](https://github.com/lagmajin/Destruction/blob/main/impact.py) ／ [lab.py](https://github.com/lagmajin/Destruction/blob/main/lab.py) ／ [fracture.py](https://github.com/lagmajin/Destruction/blob/main/fracture.py)
