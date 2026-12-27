[目次](../README.md) / 光輸送

# BVH の構築時に境界をキャッシュすると何を交換するか

BVH を構築する際、節の境界や primitive center を使って分割候補を評価する。同じ primitive の境界を複数の祖先節で再計算しているなら、構築中だけ geometry を保存すると計算を減らせる。代わりに、primitive ごとの境界と中心を置く一時メモリが必要になる。

## 計算回数の見積もり

葉が均等に分かれた二分木で、葉までの深さを $d$、primitive 数を $N$ とする。各内部節で subtree 内の全 primitive bounds を再評価する方法では、各 primitive の境界が root から葉まで最大 $d+1$ 回計算され、回数はおよそ $N(d+1)$ になる。構築開始時に各 primitive の境界を一度ずつ保存して使えば、その評価は $N$ 回で済む。減るのは境界評価の呼び出しであり、中心範囲、分割候補、partition などの走査は別に残る。

これは balanced tree の評価回数のモデルである。実際の BVH は leaf size、分割法、空間分布により深さが変わり、時間短縮率はこの回数比からは決まらない。

## 一時メモリとの交換

境界を6個の倍精度値、中心を3個の倍精度値で保存すると仮定すると、primitive あたり $9\times8=72$ bytes。$N=50,000$ なら 3,600,000 bytes の追加容量になる。実装では alignment、vector capacity、別 metadata も含めて確認する。

cache が有利かは、境界評価が何度繰り返されるかと、一時領域が CPU cache やメモリ予算に与える影響で決まる。小さい scene では一度の計算を避ける利益が少なく、巨大 scene では余分な配列が圧迫要因になり得る。`cache-build` は構築中だけの時間・メモリ交換として扱い、常駐 traversal の高速化とは分けて測る。

## 関連

- [量子化 BVH と traversal の費用](quantized-bvh.md)
- [分割候補を空のビン越しに評価する](quantized-bvh.md#空のビンをまたぐ分割候補は何回調べるか)
