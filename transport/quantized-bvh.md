[目次](../README.md) / 光輸送

# BVH の箱を量子化するとき、交差を取りこぼさないには？

各軸の全体範囲を $[a,b]$、箱の範囲を $[l,h]\subseteq[a,b]$ とする。$a<b$、整数の最大値を $Q$ とすれば、

$$
q_l=\left\lfloor Q\frac{l-a}{b-a}\right\rfloor,\quad
q_h=\left\lceil Q\frac{h-a}{b-a}\right\rceil
$$

と外側へ丸める。実数演算での復元値 $a+(b-a)q/Q$ は、下端が $l$ 以下、上端が $h$ 以上になる。元の箱と交差する光線を、この包囲だけを理由に捨てることはない。細くなった箱を最近傍丸めで復元すると、辺をかすめる光線を失い得る。

## 容量と仕事量

仮に各ノードが6個の32ビット座標と2個の32ビット索引を持つと、1ノード32バイト。座標だけ16ビットにすると20バイトになる。1024ノードなら32768バイトから20480バイトへ12288バイト、37.5%減る。全体の量子化範囲に24バイトを別途持つ場合は20504バイトになり、差は12264バイト、約37.4%。配置のパディングや追加メタデータは含めない。

復元した箱は広がるため、余分な箱や形状の交差判定が増えることがある。復元演算も必要になる。メモリ容量の比から実行時間の比は決まらない。

## 有限精度

符号化時の床・天井の前に誤差が入る可能性がある。復元した端点が元の箱を包むか構築時に検査し、内側に入れば量子化値を外へ動かす。範囲がゼロの軸は別扱いにする。光線と箱の交差判定自体にも丸め誤差があるため、箱の包囲だけで交差判定全体の安全性は保証できない。

参考　[Ylitie ほかの圧縮 BVH](https://research.nvidia.com/sites/default/files/publications/ylitie2017hpg-paper.pdf)・[PBRT の丸め誤差と交差判定](https://pbr-book.org/4ed/Shapes/Managing_Rounding_Error)

関連　[光線の探索区間を狭める](ray-bounds.md)

## 箱ごとに指数を共有すると容量は減るか

6 個の座標を符号 1 ビットと絶対値 30 ビットで表し、箱に指数を 8 ビット持つと仮定する。
密に詰めても 6×31+8=194 ビットで、バイト単位なら 25 バイトになる。
FP32 の 6 座標は 24 バイトである。共有指数だけではこの条件で容量を減らせない。
索引、配置のパディング、指数の範囲外への対応は別に数える。

共有刻みを s として下端を床、上端を天井で丸めれば、実数上で箱を包囲できる。
絶対値が 2 のべき乗に非常に近い場合、外向き丸めが 30 ビットの範囲を超えうる。
刻みを 2 倍にして再計算するか、別形式へ戻す。余分な交差候補と復元の費用も測る。


## 二段をまとめて四つの箱を検査すれば得か

二分木で現在の箱に当たり、子がともに内部節点だとする。子二つのうち当たる個数を k とすると、距離の更新や早期終了を無視した次の二段の箱検査は 2+2k 回。孫を直接四つ調べれば常に 4 回。k=2 なら 6 回から 4 回へ約 33% 減るが、k=0 なら 2 回から 4 回へ倍増する。平均で得をする条件は E[k]>1。近い物体への交差で遠い箱を途中から棄却できる場合も、一括検査には不利になる。

一方、倍精度二要素の SIMD なら四つの箱を二組で検査できる。これは理論上の組数であり、メモリからの収集、平行レイ、丸め境界の再判定の費用が残る。木をそのまま使い走査中に孫を集める方式では追加の木は不要だが、親子の索引をたどる読み出しは省けない。箱検査数と形状検査数、時間は別々に測りたい。


## 箱に入る距離が分かったらどこまで省けるか

子の箱を 8 個まとめて調べて全部に当たっても、形状を 8 組とも調べる必要はない。例えば各箱に入る距離が 1, 2, …, 8 で、最初の箱内の形状に距離 1.5 で当たったとする。残りの箱への進入距離はすべて 1.5 より大きい。各葉に 4 形状なら最悪 32 件の形状検査が 4 件で済み、理論上 87.5% 減る。最初の箱検査 8 件は残る。

条件は箱の進入距離が中の交差距離の下界であること。等距離の候補を残すなら比較は厳密な大なりにする。箱が重なりすべての進入距離が 1 なら、この例で省ける件数は 0。順序付けの比較とスタックへの距離保存だけが増える。遮蔽の有無だけを問うレイでは、遠くても確実に遮る物体に先に当たる方が速いこともある。


## 八分岐 BVH の葉を参照するために元の二分木は必要か

八分岐の BVH を二分木から作り、親の側に子の包囲箱を保存する場合を考える。葉で必要なデータが並べ替え済み形状列の開始位置と個数だけなら、元の木を残さず子の参照に埋め込める。葉に 1〜4 形状という条件なら個数から 1 を引くと 2 ビット。32 ビット中 1 ビットを葉の印に使うと開始位置には 29 ビット残る。5 個以上の葉や大きな形状列では別表か広い参照が必要になる。

8 箱の下端・上端は 8×3×2=48 成分。倍精度から単精度に替えると座標だけで 384 B から 192 B に減る。参照 8 個と有効個数を各 4 B とし、32 B 境界にそろえる例では 448 B から 256 B で約 43% 減。元の木の解放分は別に数える。変換中に元の木と変換先が同時に存在するなら、定常時とピークの容量は分けて測る。

有限な単精度範囲内で、下端を変換して元の値を上回ったら一つ下の表現値へ、上端は逆向きに直す。これで元の箱を含み、読み出し時に倍精度へ戻しても包含は保たれる。箱の拡大で余分な形状検査が増え、変換命令もかかるので容量削減率から速度は決まらない。

## 葉に球が何個あれば四つずつ調べると得か

一次レイに対して球を順番に調べる場合を考える。球数が 2, 3, 3, 4 の葉を各 1 回訪れると、判別式を 12 回評価する。4 レーンの SIMD を全葉に使うとベクトル評価 4 回で済む。発行する 16 レーンのうち有効なのは 12、稼働率は 75%。3 個以上に絞ればベクトル評価 3 回と単体評価 2 回で、ベクトル部分は 10/12。球の中心 3 成分と半径の二乗を倍精度で並べ直す追加容量は 1 組 128 B なので、この例では 512 B から 384 B に 25% 減る。索引は別に必要になる。

実際の稼働率は葉の個数でなく、訪問回数で重み付けする。影レイが先頭の球で遮られると、単体では判別式 1 回で済むのに 4 レーンを使い切る。根まで一括計算するか、判別式だけを先に調べるかでも損益は変わる。接線近くでは積和の丸めで符号が変わり得るので境界の検算も要る。

仮に形状判定が描画の 20% を占め、ここだけが 2 倍速くなれば、全体は 1/(0.8+0.2/2) ≈ 1.11 倍。仮に全て省けても 1.25 倍が上限。形状判定の結果を記録して再生すれば同じ光路で省略を試せるが、記録の読み込みとキャッシュの変化も測ってしまう。以上は計算例で、実機の速度予測には局所時間の測定が必要になる。

## 逆数を掛けるだけで箱を見落とす例

原点から方向 (1, 49, 1) に進む光線と、各軸の範囲が [1, 2]、[0, 49]、[0, 2] の箱を考える。方向を正規化しないこの例では、時刻 1 に x の下端と y の上端へ同時に着く。直接割れば 49/49 = 1。一方、倍精度の最近接丸めで 49 × (1/49) は 0.9999999999999999 になり、y から出る方が先に見える。交差区間の空判定を緩めずに置き換えると接触が消える。

例えば 8 箱を調べるとき、3 軸の両端を毎回割ると 48 回の除算。逆数を使うと除算 3 回と乗算 48 回になり、除算は 93.75% 減る。ただし演算の総数は増え、SIMD の命令数や時間は別に測る必要がある。

正の正規数の範囲で単位丸めを u とすれば、同じ差を使った逆数乗算と直接除算の比は (1−u)²/(1+u) 以上 (1+u)²/(1−u) 以下。近端と遠端の両方に誤差がある。両方を外に広げる方法のほか、正の近端だけを両端の誤差分だけ小さくする方法もある。枝刈りに使う進入距離にも補正が必要。ゼロ方向、負の距離、非正規数、オーバーフローはこの相対誤差評価の対象外になる。

## 最も近い候補だけ倍精度で調べ直せば十分か

手前に半径 1 の球、奥に壁がある。球の中心の y 座標を 33,554,433.75、x 軸に沿うレイの y 座標を 33,554,434.25 とし、z 座標は揃える。レイは球の手前から壁に向かう。実数では中心から直線までの距離は 0.5 なので、最初に球に当たる。

この範囲の FP32 の刻みは 4。中心は 33,554,432、レイは 33,554,436 に丸められ、距離が 4 になる。FP32 の候補探索が壁を選んだあと、元の倍精度レイで壁を調べ直しても壁との交点は正しい。候補の再計算は 2 個から 1 個へ半減できるが、この例では一番近い物体が変わってしまう。壁の再計算が失敗したときだけ全件を調べ直す方式でも検出できない。

大きな共通オフセットを倍精度で取り除いてから座標を変換すれば、この例の差は保存できる。候補を探すときだけ半径を広げる方法では、誤検出の再検査が増える。さらに広げた形状同士で交点の順序が逆転し得る。最近の 1 個だけを返す探索で固定幅の余裕を付けても、一般の正しさは保証できない。遮蔽判定にまで広げた半径を使うと、本来通る光を遮ってしまう。

## 三角形 packet は葉の lane が満杯でも速くなるとは限らない

1 ray × 4 triangle の AVX2 判定をBVH葉へ入れる場合、lane利用率だけでは速度を予測できない。葉単位の分岐、SoA配列の読み出し、BVH traversal、packet用データの準備と追加メモリが残るためである。全走査kernelの速度比を、そのままBVH全体へ外挿しない。

規則的な床グリッドを512〜32,768三角形に拡張したCPU実測では、すべての候補が4件の完全packetとなり、lane利用率は100%だった。それでも同じレイ列による15組のpacket/scalar時間比中央値は1.012、1.001、0.986、0.992で、試行範囲はすべて1をまたいだ。明確な時間短縮は確認できない。32,768三角形では葉配列が7,077,888 bytes（約6.75 MiB）、準備に中央値3.642 msを要した。これは照会反復時間と別の費用である。

この測定はCore i7-13700KF、MSVC 19.51 Release、固定24,576レイ、規則的な三角形床に限る。乱れたmesh、材質処理、複数worker、更新費込みの描画全体は未評価。packet化を採用する判断では、完全な候補被覆やlane効率に加えて、paired時間分布、準備費、追加容量を測る。[条件と全試行](https://github.com/lagmajin/raytracing-research/blob/main/docs/simd-triangle-packet.md#bvh-%E8%91%89%E3%81%A7%E5%A4%A7%E3%81%8D%E3%81%AA%E4%B8%89%E8%A7%92%E5%BD%A2%E9%9B%86%E5%90%88%E3%82%92%E6%B8%AC%E3%82%8B)

## SIMDで同じ行列式を二度割るとき逆数を共有できるか

4レーンの三角形判定で、各レーンの分子 `a` と `b` を同じ行列式 `det` で割るなら、`a/det` と `b/det` の代わりに `invdet=1/det` を一度求めて両方へ掛ける候補がある。実数演算では等価だが、有限精度では丸め位置が変わるため、境界のhit ID・距離を照合する必要がある。

AVX2倍精度packetでは、`s` と `q` の2回のベクトル除算を、逆数ベクトル除算1回とベクトル乗算2回へ置換した。Core i7-13700KF / MSVC 19.51 Releaseで512面と2048面を測り、30 processそれぞれで7回の順序ランダム化測定を実施。kernel時間比（逆数版/通常版）の中央値は0.969と0.945、process比のbootstrap95%区間は[0.954, 0.985]と[0.941, 0.959]だった。この全走査kernelでは約3〜6%短かった。process比の範囲はそれぞれ0.884〜1.069、0.899〜1.001で、個別runの揺れも残る。

一次・固定二次レイ、1面tail、頂点/辺/内部面上/平行の24,704照合では、元のdoubleスカラー交差とID・距離・法線が完全一致した。さらに長さ尺度1e-3〜1e6、細長さ比1e-2〜1e-6のparser受理11条件でも、各24,584照合でID・距離が完全一致した。これはBVH込みの速度倍率ではなく、レイから全三角形を走査するkernel区間だけの測定である。[全試行と実装条件](https://github.com/lagmajin/raytracing-research/blob/main/docs/simd-triangle-packet.md#共有-determinant-の除算を一度にまとめる)・[条件probe JSON](https://github.com/lagmajin/raytracing-research/blob/main/docs/measurements/triangle-packet-conditioning.json)

BVH traversal込みでも同じ候補が得か確認するため、規則的な床4条件で逆数determinant packetを通常packetとpaired比較した。Core i7-13700KF、AVX2、30 process、同じ24,576 ray。比（逆数版/通常版）の中央値はgrid 16²/32²/64²/128²で1.003/1.003/1.022/1.016、各95% bootstrap区間は[0.980,1.041]/[0.943,1.039]/[0.981,1.068]/[1.000,1.070]だった。hit IDと距離はcoreと全rayで一致したが、kernel単独の短縮はtraversal込みでは観測できなかった。SIMD演算を減らしても枝判定や呼び出しの費用が残るため、局所kernelの短縮を描画全体へ外挿できない例である。[条件と全標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/simd-triangle-packet.md#逆数-determinant-をbvh葉へ入れる)

### 葉packetの低稼働fallbackはsceneで変わる

4-wide triangle packetで、純三角形BVH葉のサイズが閾値未満ならscalarへ戻した。不規則320三角形sceneはthreshold1でlane利用率0.748〜0.777、混在scene（320 triangles + 160 spheres + 160 quads）は三角形candidateのcoverageが0.247〜0.266、lane利用率0.705〜0.708だった。threshold4でlane枠は満杯になるが、packet対象は不規則sceneで120〜140件、混在sceneで16〜24件まで減り、残りをscalarで調べる。

30 paired process×3 scene seedのthreshold/all-packet時間比中央値は、不規則sceneのthreshold2/3/4で0.999/1.017/1.007、混在sceneで0.997/0.980/1.004。run間の範囲は広く、seedによって有利な閾値も揃わない。thresholdを上げてlane効率だけを良くしても、仕事をscalarへ移す費用を回収するとは限らず、この範囲では汎用閾値を選べなかった。全閾値で24,576 rayのhit ID・距離・法線はbaselineと一致。[条件・全データ](https://github.com/lagmajin/raytracing-research/blob/main/docs/simd-triangle-packet.md#葉の低稼働時にスカラーへ戻す)

### AVX2 aligned load は packet の型で保証する

AVX2 の `_mm256_load_pd` は読み出し元の32-byte alignmentを要求する。配列の実アドレスが偶然揃うことに頼らず、packet型へ `alignas(32)` を付け、`alignof(Packet)` と `sizeof(Packet)` の32-byte整合を `static_assert` で固定する。C++17以降の標準アロケータを使う `std::vector<Packet>` は over-aligned な要素型のalignmentを扱えるが、probeでは先頭アドレスも実行時確認すると契約違反を早く検出できる。

三角形4面packetでは型alignmentを32-byteにしても要素サイズは512 bytes（4面あたり128 bytes）のまま。MSVC Releaseのfocused probeでalignment 32を確認し、24,704交差がdouble scalar基準と一致した。BVH混在probeも24,576 rayで一致した。葉の端数packetは`faces.size()`由来のactive-lane maskでmetadata参照を制限し、padding値に依存しない。これは不正なaligned loadと無効lane参照を防ぐ正しさ・移植性の確認で、速度向上の測定ではない。[実装条件](https://github.com/lagmajin/raytracing-research/blob/main/docs/simd-triangle-packet.md#avx2-load-の-alignment)

### BVH葉の交差metadataをpacketと重複して持たない

4-wide triangle packetが交差に使う幾何情報を保持しているなら、同じ葉にscalar fallback用の全 `FaceData` を重ねて保存する必要があるか確認したい。IDとhit normalだけを別metadataにすれば、AVX2 packetを維持したまま葉の追加配列を減らせる。今回の型では full record はID+`FaceData`で88 B/triangle、compact recordはID+normalで32 B/triangle。packetの128 B/triangleを含めると葉専用配列は216から160 B/triangleとなり、56 B（25.9%）減る。32,768面では1,835,008 B（1.75 MiB）を節約した。

Core i7-13700KF / MSVC Releaseの固定床gridで、active-lane maskを明示したkernelを再測定した。packet4 traversal時間のcompact/full比中央値は512/2,048/8,192/32,768面で0.978/0.997/0.974/1.010。4サイズともbootstrap 95%区間が1を含み、32k面で前回見えた速度短縮は再現しなかった。leaf専用メモリの25.9%削減は同じままなので、速度ではなく容量差を結果として残す。

build時間の差は配置だけの効果ではない。full版はleafへ `FaceData` を再計算・複製し、compact版はBVH構築済みscene配列のnormalを再利用した。変形後の再build費、全render時間、複数threadは未測定。比較条件とpaired全標本: https://github.com/lagmajin/raytracing-research/blob/main/docs/simd-triangle-packet.md#葉packetの重複facedataを省く

### AVX2 packetのdeterminantを保存値と再計算で比べる

三角形のGram determinant `det = uu*vv - uv*uv` は幾何形状が固定なら事前計算できる。4-wide packetへdoubleを1 laneあたり1つ持つと32 B/packetを使うため、交差時のSIMD乗算2回と減算1回で置き換える案を測った。packet本体は512 Bから480 B、compact leaf全体では160 B/triangleから152 B/triangleになり、leaf専用storageを5%削減した。32,768三角形で256 KiBの差だった。

Core i7-13700KF、MSVC Release、規則床4サイズ、各30 paired process・同一24,576 raysのleaf traversal計測をactive-lane mask追加後に再実行した。再計算/保存時間比の中央値は1.021/1.000/0.996/1.014で、4サイズすべてのpaired-bootstrap 95%区間が1を含む。保存量は減るが速度短縮は確認できなかった。固定条件内の全rayでhit ID・距離・法線は完全一致した。

これはAVX2 doubleと固定規則格子の測定で、別CPU、複数worker、全render、動的形状更新は未評価。再計算値とpaired全標本: https://github.com/lagmajin/raytracing-research/blob/main/docs/simd-triangle-packet.md#determinantを保存せず葉走査で再計算する

### triangle dataをleafごとのAoSoA4からscene-wide SoAへ移す

BVH orderでtriangle属性を一度だけSoA配列へ並べ、leafのprefix indexから4件をロードする方式を比較した。leaf内の形状は連続するが開始indexのalignmentは保証されないため、AVX2ではunaligned loadを使う。hit後にprimitive IDをscene orderから戻し、normalを既存face cacheから読む処理も時間に含めた。

Core i7-13700KF / MSVC Release、規則床4サイズ、各30 paired process、同じ24,576 rays。SoA/leaf packet時間比の中央値は512/2,048/8,192/32,768面で1.112/1.094/1.067/1.083、paired-bootstrap 95%区間は全て1を上回った。scene-wide SoAはleaf専用storageを17.5%減らし、BVH後のpacking時間も短かったが、query loopでは6.7〜11.2%遅かった。つまり連続属性配列の容量や変換効率が良くても、unaligned loadとindex復元込みの実走査が速いとは限らない。

320 triangleの不規則sceneを3 seedで調べるとSoA/packet時間比中央値は1.122〜1.174で、全seedの95%区間が1より上だった。160 sphereと160 quadを加えたmixed sceneでは中央値1.016〜1.025、区間は1を含み速度差を確定できない。storage削減率は不規則sceneで32.9〜35.0%、mixedで56.6〜58.1%。build時間は6 sceneすべてSoA側が短かった。leaf traversalのSoA遅れは単純な格子だけではなく不規則triangleでも再現し、mixedではscalar workと低packet coverageのため差が小さくなる。

これらは1 CPUのleaf loopであり、複数workerや全renderへの外挿はしていない。[条件とpaired全標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/simd-triangle-packet.md#不規則・mixed-sceneでglobal-soaを確認)・[規則grid](https://github.com/lagmajin/raytracing-research/blob/main/docs/simd-triangle-packet.md#per-leaf-aosoa4とscene-wide-soa)

### BVH葉のAoSoA幅を増やすと隣接leaf共有で速くなるか

4 triangle単位のAVX2交差kernelを保ったまま、leafごとの4-lane groupをAoSoA4/8/16 blockへ詰めた。幅8/16なら隣り合うleaf groupを同じblockにできるが、1 rayが読む範囲は各leafの4 laneのまま。Core i7-13700KF / MSVC Release / AVX2 double、512〜32,768 triangleの規則grid、同じ24,576 rays、各30 paired processで比べると、幅8/4時間比は1.020/1.029/1.012/1.024、幅16/4は1.003/0.992/0.965/1.000。全paired-bootstrap 95%区間が1を含み、安定した速度差は確認できなかった。

storageは全幅で同じだった。block幅を広げるとblock個数が減る一方、triangle payloadの総bytesは変わらず、leafからblock/offsetを引く参照表が必要だからである。つまり隣接leafを同一cache blockへ並べる配置だけでは、この単一ray traversalの局所性改善を実測できなかった。複数rayを束ねた走査、別CPU、全描画では未評価。[全標本・実装](https://github.com/lagmajin/raytracing-research/blob/main/docs/simd-triangle-packet.md#per-leaf-aosoa4816-blockを比較する)

大きなtriangle集合でも同じ傾向か、384×384セル・294,912 triangleの波状地形に36灯sceneを合わせ、幅4/8/16を各30 paired processで比較した。Core i7-13700KF、同じ24,576 rays、幅順とkernel mode順をshuffleし、各方式の全ray hit ID・距離・法線を照合した。width/4時間比中央値は幅8で1.030 [paired bootstrap 95%: 0.959–1.085]、幅16で1.059 [0.973–1.108]。どちらも区間が1を含み、速度差は確認できない。storageは幅4/8で48,856,252 B、幅16で48,857,276 B。最後のblock paddingの1,024 Bを除けば同じ量であり、約49 MBのpayloadでは差が小さい。scene traversal loopだけの結果で、全描画時間には外挿していない。[全paired標本と再現コード](https://github.com/lagmajin/raytracing-research/blob/main/docs/simd-triangle-packet.md#294912-triangleの地形でもaosoa幅を確認する)


## 支配軸でレイを正規化するとCPUの箱検査は速くなるか

支配方向成分を1にする座標変換で、AABBの3軸スラブ検査のうち1軸を省く手法が提案されている。公開論文はCPU上の特定実装で約10.9〜13.8%の短縮を報告するが、論文自身もレイごとの変換費とSIMD配置を含む条件を分けて調べている。演算が減ることだけでは、別のBVHやCPUで速いとは決まらない。[Friederichsほか、2025](https://doi.org/10.1111/cgf.70041)

手元のdouble精度AVX2 probeでは、1本のレイ変換を32個の箱へ再利用する固定box replayを行った。Core i7-13700KF、Clang 22.1.3 Release、16,384 rays × 32 boxes、30 processの中央値で、Cornellのaxis-normalized/scalar 3軸比は1.289だった。さらにnode数の多いmany_lightsでも、524,288組のhit maskを全方式で照合したうえで同じ比は1.397（process範囲1.338〜1.496）。このreplayでは変換を計時に含め、各組のbox hitを比較した。

同じmany_lights入力のAVX2 4-ray/4-box divide maskはscalar 3軸の0.484倍だった。つまりこの実装・CPUでは、1軸を省く算術より4-lane処理の効果が大きかった。これは独立したnode-box pairの再生であり、BVHの親子依存、近いhitによる枝刈り、形状検査を含む実traversalや全描画の高速化を示さない。また論文の対象プロセッサ・コンパイラと異なるため、論文値への反証ではない。

再利用回数を増やしても遅れが縮まらない場合は、変換の除算・FMAや追加clip、スカラ実装のvectorization差が節約分を超える可能性がある。どれが主因かを切り分けるには、変換済みrayを計時外で作るkernel-only条件と、変換込みの実運用条件を併記し、同じray・box列で測る必要がある。今回の実装では変換をrayごとに一度作っているため、その差は未測定。

[raytracing-researchの条件・全標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/measurements/axis-normalized-box-replay-many_lights.json)・[固定box replayの実装と比較表](https://github.com/lagmajin/raytracing-research/blob/main/docs/bvh-ray-packet.md#axis-normalized-ray-box-intersection固定box-replay)

### 同じ判定を実binary BVHへ入れると

固定node-box pairだけでは木の枝刈りや形状処理を含まない。そこで同じSAH binary BVHをたどり、box predicateだけをaxis-normalizedへ置換して、各rayの変換費も時間に含めた。camera / random ray、Cornell / many_lights / 384×384地形の6条件を30 processずつ測定し、hit ID・距離・normalはbinary scalarとAVX2 BVH8の両方へ完全一致した。

axis-normalized / binary scalarの時間比中央値は順に、Cornell camera 1.056 [process bootstrap median 95%: 1.047–1.070]、random 1.173 [1.160–1.182]、many_lights camera 1.087 [1.061–1.095]、random 1.122 [1.114–1.135]、terrain camera 1.052 [1.037–1.065]、random 1.039 [1.030–1.055]。全条件で遅く、固定box replayより差は縮んだが逆転しなかった。AVX2 BVH8の中央値時間は全条件でさらに短い。

これは単一CPUのray intersection workloadであり、全描画、複数worker、GPUへの効果ではない。差が縮む理由はnode検査数やpruningがbox-only replayと異なるためと考えられるが、費用項目別には分解していない。[実装・90 process分のcamera/random標本](https://github.com/lagmajin/raytracing-research/blob/main/docs/measurements/axis-normalized-bvh-traversal.json)

## 箱の判定で引き算の後に余裕を足せば十分か

方向の逆数を掛けたときの丸めと、入力を単精度に直したときの丸めは別々に起こる。例えば原点 $(2^{24}+0.25,0,0)$、方向 $(-0.25,1,1)$ のレイが一点 $(2^{24},1,1)$ に触れる時刻は 1。ところが原点の x を先に FP32 に丸めると $2^{24}$ になり、x だけ差が 0 になる。0 に少し大きな係数を掛けても、他の二軸の時刻 1 は含められない。

原点を丸める前の値が入る小区間で表し、箱の下端から原点の上端、上端から原点の下端を引く。方向が負なら両端の順序を入れ替える。逆数や積の丸めにも余裕を持たせ、後から枝を捨てるときも同じ進入距離の下界を使う。大きな平行移動では区間が広がって余計な候補が増える。範囲外で倍精度に戻す条件も合わせて決める。

[境界に偏らせた 449,817 箱の試験](https://github.com/lagmajin/raytracing-research/blob/066b8c0e0dd995af2ec72a5b9768e7333fc6d73f/tests/interval8.cpp)では、倍精度で当たる 176,646 箱をすべて残した代わりに 198,217 箱を余分に残した。これは取りこぼしを調べる試験の結果で、通常のシーンの割合を示す値ではない。[900 球の CPU 計測](https://github.com/lagmajin/raytracing-research/blob/066b8c0e0dd995af2ec72a5b9768e7333fc6d73f/docs/core-bvh.md)では、4 箱ずつの判定を 8 箱ずつにすると論理的な組数は 909,278 → 455,208（49.9% 減）、形状検査は 200,471 → 201,564（0.55% 増）、描画は 43.77 → 40.86 ms（6.6% 減）だった。時間は Core i7-13700KF の 1 スレッド、96×96、4 spp、深さ 5、5 シードの中央値。画像は同じだった。

## SIMD の組数を減らすと節の訪問が増える理由

横幅 64 の画面を幅 8、8、16、16、16 の重ならない 5 枚の帯に区切り、各列の中心を通るレイを 1 本ずつ飛ばす。4 箱を一緒に調べる機械で、根から 5 枚に直接分岐すれば、64 本で 128 組を検査する。先頭の 2 枚を 1 箱にまとめれば、根は 4 箱で済み、その下の 2 箱へ進むのは 16 本だけになる。

|理論値|根から 5 分岐|根から 4 分岐、うち 1 子から 2 分岐|増減|
|---|---:|---:|---:|
|4 箱単位の組数|128|80|−37.5%|
|内部節の訪問|64|80|+25%|
|有効な箱検査|320|288|−10%|

8 箱を一度に扱えれば最初の配置は 64 組で済み、組数の優劣も逆転する。実際には節の読み込み、順序付け、スタックも必要になる。[18,432 三角形の実験](https://github.com/lagmajin/raytracing-research/blob/066b8c0e0dd995af2ec72a5b9768e7333fc6d73f/docs/core-bvh.md)でも、倍精度 4 箱単位の組を 1,411,891 → 1,177,390 に減らす組み替えで、訪問は 715,902 → 952,016、同じ CPU 条件の描画は 63.40 → 69.25 ms に増えた。評価式を決めるときに、節の費用を 0 と置くとこの逆転を見逃しやすい。

## 空のビンをまたぐ分割候補は何回調べるか

形状の重心を軸ごとに区間（ビン）へ入れて、隣り合うビンの境界で左右に分ける。左右の個数と包囲箱の表面積だけで費用を求めるとする。空の区間を越えても、左右の集合は変わらない。空でないビンが $g$ 個なら、両側に形状がある異なる分け方は $\max(0,g-1)$ 個である。

例えば 16 ビンのうち 0、5、15 番だけに重心があれば、15 境界を全部列挙する代わりに 2 候補（86.7% 減）で足りる。これは 1 軸上の候補数の試算である。重心の集計、占有マスク作成、形状の並べ替えは残る。同点のときの木を保つには、元と同じ向きで境界を走査し、各組で最初だった境界を残す。分割面までの距離を費用に使う場合や、面をまたぐ形状を複製する場合には、この省略は成り立たない。

## 葉だけを動かすと丸めの余白が積み重なるか

子の下端を格納できる最大の下側の値へ写す操作を $D$ と書く。有限で表現範囲内なら単調で、格納済みの値にはもう一度適用しても変わらない。したがって

$$
D(\min_i x_i) = \min_i D(x_i).
$$

上端は上側への丸めと最大値に置き換える。これなら親は子の格納値を集めるだけでよい。余白を葉で一度足した後、内部節ごとにさらに 1 ULP 広げる必要はない。子を集め直した親の箱が変わらなければ、その先の箱も変わらない。ただし同じ箱の内側で形状は動いている。交差判定用に別に保存した球の中心や、光源の重心は更新する。

8 分岐で葉が $8^4=4096$ 個の完全な木なら、1 個の葉の移動で集め直す内部節は最大 4 個。全体の $1+8+64+512=585$ 個から 99.3% 減るという数え方になる。親の逆引き、更新の重複除去、木の重なりが増したあとの走査時間は含まない。全葉が動くと逆引きに利点はない。

関連　[同じ木を使って経路を再利用する条件](temporal-visibility-margin.md#動く形状に当たらなかった経路を保存してよいか)・[小さな球の交差で失われる桁](small-sphere-intersection.md)

## 一次レイを4本束ねる余地はどれだけあるか

4レーンの倍精度演算で、1本のレイと4箱を調べる方法から、4本と1箱を調べる方法へ切り替える。子が5個なら前者は4本で8組、後者は5組で済む。8個ならどちらも8組。共通の枝を追う間だけ束ねて、分岐後に箱側の並列化へ戻すと、子の整列と切り替えの費用が残る。

[フルHDの室内2景](https://github.com/lagmajin/raytracing-research/blob/9846919/docs/interior-bvh.md)では、浴室の箱検査のSIMD組数は212,702,245から212,385,379へ約0.15%減った。箱の検査数を4倍の組数で割った充足率は98.865%から99.013%に上がったが、パケット単独での描画中央値は569から677 msへ増加した。台所でも組数削減は約0.05%にとどまった。CPUの命令稼働率やキャッシュミスは未計測。空きレーンが元々少ない場合、束ねる前に削減できる組数の上限を調べたい。

### 直前の束で節の共有を予測できるか

横4画素が共通に通る節が8未満、または箱のSIMD検査を1組も節約できなければ次の7束を個別に追跡する。[CPUの室内2景での実測](https://github.com/lagmajin/raytracing-research/blob/d5ac932/docs/interior-bvh.md)では、フルHD・1 sppで束を作る回数が518,400から浴室90,053、台所90,655へ約83%減った。一方、箱側SIMDだけの探索に対する節約は浴室で79,934組（常時束ねると316,866組）、台所で54,248組（同110,745組）に縮んだ。

個別に追跡しても箱検査は残る。束を作る手間を省くと共有できた節も逃す。自動選択単独の描画時間は箱側SIMDに対しそれぞれ5.47%、3.75%増えた。画素は一致したが、この閾値では安定した短縮を確認できない。

### 葉の外積を保存する価値はあるか

倍精度の原点と2辺は72 B。外積24 B、内積3個と行列式32 Bを加えると128 Bになり、別のキー8 Bを含めて136 Bを使う。派生量を交差時に再計算してキーを同居させれば80 Bで済む。容量は41.18%減る。16 B整列なら64 Bライン内の開始位置は0、16、32、48のいずれかで、80 Bは常に2ラインに収まる。途中で棄却する場合や隣接する葉を再利用する場合、ライン数から実際のメモリ転送量は決まらない。

[CPUでの室内2景の比較](https://github.com/lagmajin/raytracing-research/blob/acccae9/docs/interior-bvh.md)では、一次レイの自動選択を併用したフルHD・1 sppで描画中央値が浴室2.84%、台所3.30%短縮した。各8組中6組で短縮し、出力はバイト一致。箱側SIMDだけでは短縮したのは3組と4組だった。再計算には演算が必要で、キャッシュミスは未測定。別の浮動小数点最適化で積和の丸めが変わる可能性も残る。
