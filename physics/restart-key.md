[目次](../README.md) / 物理計算

# 再開ファイルの設定キーに何を含める？

## 疑問

PyroLab の `restart.bin` は同じ設定で再開するときだけ使える。設定を変えた再開を拒否するために、キーへどの設定を含める必要があるか。含め忘れると何が起きるか。

## 観察

以前のキーは、基本の移送・燃焼の係数と、`whirl` や `surge`、`orb` など一部の追加設定だけを並べていた。後から追加された燃焼・微視モデルの設定（`--strain-quench`、`--oxygen-limit`、`--flame-speed`、`--diffusion`、`--pool-radius`、`--radiation`、`--disturbance`、`--shredding`、`--expansion`、`--viscosity`、`--attract`）は入っていなかった。

- 再現: 横24の `fire` を `--checkpoint 15` で30ステップ走らせ、`--resume 1 --pool-radius .25` を付けて再開すると、変更前は「Resuming after step 15」と表示して受理された。プールの燃料供給が15ステップ目から始まる、元の連続実行とは別の場になる。
- 変更後は同じ操作が「checkpoint settings differ from current run」で終了コード1になり、`metrics.csv` は書き換わらない。`--diffusion .1` でも同様。
- 描画だけの設定（`aov`、`debugView`、`tempGain`、`tempBias`、`blueFlame`）は格子を変えないので、キーに含めなくても再開後の場は変わらない。再開時に画像を作り直す設定は、入力が同じなら同じ画像になる。
- 新しい設定を追加しても、初期値のままなら以前のキーと同じ文字列になるよう、非既定値のときだけ追記した。そのため既定設定の古い再開ファイルはそのまま読める。

## 実装上の注意

- 浮動小数は既存の書式（`std::hexfloat`）のまま並べ、丸めで別の値が同じキーにならないようにする。
- 設定を追加したら、その値がソルバーの保存状態や次ステップ以降の場に影響するかを確認し、影響するならキーへ、描画だけなら不要と判断する。判断をコメントに残す。
- テストは C++ の `test_effects` で `runKey` が設定違いで変わることを確かめ、CLI では実際の再開が拒否されることを確認した。

## 参考資料

- [PyroLab の変更（580b27c）](https://github.com/lagmajin/PyroLab/commit/580b27c) — `volume/checkpoint.h` の `runKey`
