[目次](../README.md) / 画像処理

# 新しい描画オプションを全シーンで組み合わせても壊れない？

## 前提

PyroLab には13種類の `--scene` があり、近年 `--passes`、`--vortex`、`--veer`、`--orb-motion`、`--debris-impact`、`--ember-coupling`、`--tone`、`--dither`、`--blackbody` を加えた。これらをシーンごとに組み合わせ、非有限値やスレッド数依存が出ないか一括で確かめた。

## 条件

横24、30ステップ、`--cache 30`、`--passes beauty,alpha,depth,heat`。シーン別の追加:

- fire: `--embers 4 --ember-coupling .5 --ember-ignite 1`
- tornado: `--storm severe --evolve 1 --satellites 3 --debris 8 --orb .1 --orb-motion 1 --veer .5`
- volcano: `--debris 8 --debris-impact 1 --vortex 1`
- burst: `--shock 1`、thunder: `--lightning 1`
- その他の蒸気・雲・霧・キノコ・延焼・噴流・打上げ: `--vortex 1` ほか各シーンの既定に近い設定

`OMP_NUM_THREADS` を1と2にして実行し、30ステップ目の `fields00030.npy` のハッシュを比べた。

## 観察

13シーンすべてで終了コード0、キャッシュと `passes.csv` が生成され、1スレッドと2スレッドの格子はバイト一致した。

最終フレームの正面 beauty パスの統計:

| シーン | 平均 | 最大 | 飽和率 | alpha 非ゼロ率 |
|---|---:|---:|---:|---:|
| mushroom | 27.8 | 126 | 0 | 9.8% |
| steam | 30.1 | 130 | 0 | 12.2% |
| volcano | 30.3 | 161 | 0 | 15.6% |
| spread | 31.1 | 137 | 0 | 19.6% |
| fog | 32.3 | 173 | 0 | 11.6% |
| thunder | 37.5 | 159 | 0 | 24.1% |
| burst | 41.1 | 135 | 0 | 36.8% |
| fire | 41.5 | 254 | 0 | 14.5% |
| cloud | 45.4 | 186 | 0 | 32.2% |
| fireworks | 49.2 | 255 | 2.11% | 0.4% |
| tornado | 54.3 | 160 | 0 | 57.1% |
| jet | 91.3 | 238 | 0 | 50.9% |
| launch | 104.7 | 255 | 0.32% | 12.3% |

- 飽和が目立つのは fireworks だけ。体積の被覆は0.4%しかなく、輝点は炸裂点の閃光と星の芯によるもの。花火として意図した見た目で、不具合とは判断しなかった。
- tornado は横24でも体積が画面の57%を覆う。heat パスが0なのは、竜巻の発生源が熱を持たないため（期待どおり）。
- jet と launch は平均が明るい。どちらも噴出口の発光が強い設定。

## 限界

- 小さな格子・短いステップの煙テストで、画質の良し悪しを測るものではない。
- パス統計は画像ごとの集計で、時間方向の安定性や見た目の自然さは含まない。
- 各シーンの追加オプションは一例で、すべての組み合わせを網羅していない。

## 参考資料

- [PyroLab（f7b45a9）](https://github.com/lagmajin/PyroLab/commit/f7b45a9) — 検証に使った時点のビルド
- 出力は `build/sweep/`（Git 管理外）
