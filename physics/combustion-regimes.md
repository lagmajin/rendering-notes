# ジェット火炎がノズルの根元から浮き上がるのはなぜ？

高速な燃料ジェットでは、ノズル直上のせん断層で局所的なひずみ速度が大きくなり、反応帯が定着できずに消炎（リフトオフ）する。下流で減速・混合が進んだ位置から再び着火し、反応帯の青炎と煤の黒体放射（黄炎）が分離して現れる。

## 前提

- 3次元格子流体（温度 `heat`、燃料 `fuel`、酸素 `oxygen`、反応帯強度 `react`、煤 `smoke`）を用いる。
- 既存の標準燃焼（`strainQuench = 0`, `oxygenLimit = 0`, `flameSpeed = 0`）を壊さないよう、各現象はパラメータが正のときのみ有効化する。
- 検証は [lagmajin/PyroLab](https://github.com/lagmajin/PyroLab/commit/66105fc) の `volume/solver.h` と `volume/test_effects.cpp` で行った。

## 式とモデル

### 1. 速度勾配による消炎（リフテッド火炎・吹き飛び）

中心差分で求めた速度勾配テンソル $\nabla \mathbf{v}$ のフロベニウスノルム二乗 $|\nabla \mathbf{v}|^2$ と流速二乗 $|\mathbf{v}|^2$ から、局所的な反応抑制係数 $q \in (0, 1]$ を置く。

$$
q = \frac{1}{1 + k_{\text{quench}} \left(4|\nabla \mathbf{v}|^2 + |\mathbf{v}|^2\right)}
$$

$k_{\text{quench}}$（`strainQuench`）を大きくすると、ノズル縁のせん断が強い領域で $q \ll 1$ となり、反応が下流へ押し流される（リフトオフ）。さらに大きくすると全域で反応が維持できず吹き飛び（Blow-off）に至る。

### 2. 青炎（反応帯）と黄炎（煤）の 2 層分離

燃焼量 $\Delta b$ に比例して反応帯強度 `react` を更新し、速い減衰（$\times 0.78$）を掛けることで、いま反応が起きている薄い面だけを残す。描画時は `react` による青〜シアン発光と、`heat` による煤の黒体放射（黄〜オレンジ）を独立に加算する。

### 3. 予混合火炎の逆流（フラッシュバック）と拡散燃焼

- **フラッシュバック**: 温度勾配 $|\nabla T|$ に燃焼速度 $S_T$（`flameSpeed`）を掛けた $S_T |\nabla T|$ を加熱項に加えることで、下向きの流れに逆らって上流へ火炎面が伝播する。
- **酸素制限（バックドラフト）**: `oxygenLimit > 0` のとき反応率に $\text{clamp}(O_2 \cdot k_{O_2}, 0, 1)$ を掛けて酸素を消費するため、酸素欠乏時は未燃ガスが残り、酸素流入で急激に再燃焼する。
- **無重力燃焼**: `buoyancy = 0` かつ `diffusion > 0` とすることで、上昇気流のない等方的な拡散球状炎になる。

## 観察・測定結果

`volume/test_effects.cpp`（コミット `66105fc`）での数値検証により、以下を確認した（`PASS`）。

- `strainQuench = 1.5` のとき、ノズル根元（$y \in [2, 5]$）の `react` 合計が `strainQuench = 0` より低下し、`strainQuench = 50` では `react < 0.05` となり吹き飛びが起きる。
- `oxygenLimit = 1.0` のとき、`oxygen = 0` の高温未燃セルは反応せず、`oxygen = 1.0` のセルでは反応が進み酸素が消費される。
- `buoyancy = 0`, `diffusion = 0.1` のとき、中心着火から上下対称（$|T_{\text{up}} - T_{\text{down}}| < 0.05$）に熱が広がる。

## 参考資料

- [lagmajin/PyroLab@66105fc](https://github.com/lagmajin/PyroLab/commit/66105fc)
