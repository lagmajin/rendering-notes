[目次](../README.md) / シェーディング

# 亀裂の表示を、木から網へ広げるには？

応力波の前線を最小コスト経路で解くと、セルごとに親が 1 つ決まる。その辺を描くと亀裂は「1 本の木」になるが、実際の破面は枝分かれする。

前提は [Destruction](https://github.com/lagmajin/Destruction) の `fracture.Panel.cracks`。セル $j$ の親を $i$ とすると、表示用の負荷は経路の重ね合わせで

$$
L_j=A_j+\sum_{i\to j}A_i\,T\exp(-\Delta s/\ell)
$$

$T=0.96$、$\ell$ は波の減衰長、$\Delta s$ はセル中心間の距離。$L_j$ は根の振幅で上限を切る。

## 枝をどう選ぶ？

$L_j\ge0.6$ のセルについて、隣接セルのうち

- 既に描いた辺でない
- 木の親子関係でない（$k\ne\mathrm{parent}(j)$、$\mathrm{parent}(k)\ne j$）
- $L_k\ge0.6$

を満たす最も明るい $k$ を 1 本だけ追加する。辺は継ぎ目のキーで重複を除く。

| 質量 | 木の辺 | 表示の辺 | 枝 |
|---:|---:|---:|---:|
| 12 | 107 | 182 | 82 |
| 14 | 107 | 203 | 97 |
| 18 | 107 | 211 | 104 |
| 36 | 107 | 210 | 103 |

ガラス質量36の最初の衝突では、木の 107 辺が 210 辺になった。

**見落としやすい点**　これは表示だけの変更で、分離判定は最小経路の場を使うため破片数は変わらない。枝を足すと辺の集合はもはや「時間順に伸びる前線」ではないので、テストは前線の連結性ではなく、各辺が隣接する継ぎ目かどうかで確認する。しきい値 0.6 は負荷の正規化に依存し、上限の切り方や透過率を変えると再校正が要る。

---

参考　[Destruction の fracture.py](https://github.com/lagmajin/Destruction/blob/main/fracture.py) ／ [wave-calibration.md](https://github.com/lagmajin/Destruction/blob/main/docs/wave-calibration.md)
