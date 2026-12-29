# 3D Rendering Notes

光の振る舞い、材質の見え方、物体の動き、画像処理を、ひとつの疑問から読み解く日本語のメモ集。式の前提と、手元で確かめられる数値例を残す。

## 疑問から探す

[光輸送](#光輸送) · [画像処理](#画像処理) · [物理計算](#物理計算) · [光学](#光学) · [音響](#音響) · [シェーディング](#シェーディング) · [色管理](#色管理) · [パーティクル](#パーティクル)

### 光輸送

[皮と切断面の領域番号](transport/sampling.md#皮と切断面の材質が違うとき光はどこで外に出るか)・[散乱板の透け方の検算](transport/sampling.md#散乱する板の透け方を直達光だけで検算できるか)・[RGBで自由行程を共有する条件](transport/sampling.md#rgbで自由行程を共有する条件)

[円柱の分割数と幾何誤差・三角形数](transport/cylinder-polygon-error.md)・[拡散球の無限反射](transport/diffuse-cavity.md)・[円板の遮蔽区間](transport/diffuse-cavity.md#黒い円板で遮られる方位角)・[周波数別の反射解](transport/diffuse-cavity.md#方位ごとの無限反射を周波数で解く)・[部分的な塗り替え](transport/diffuse-cavity.md#部分的な塗り替えと反射の更新)・[応答の回転参照](transport/diffuse-cavity.md#展開せずに応答を回転する)・[周波数行列の分割](transport/diffuse-cavity.md#周波数を捨てずに行列を分割する)・[半球の消去](transport/diffuse-cavity.md#半球を消去すると何が減るか)・[高周波の反復](transport/diffuse-cavity.md#高周波では往復行列を作らずに済むか)・[編集時の残差検査](transport/diffuse-cavity.md#編集ごとに全点を検査する必要はあるか)・[局所成分の分離](transport/diffuse-cavity.md#単位応答の山を重複して数えない)・[間接反射の面積上界](transport/diffuse-cavity.md#面積だけで間接反射を上から抑える)・[半周の累積和](transport/diffuse-cavity.md#半周の累積和から全周の影を引く)・[検査の列分割](transport/diffuse-cavity.md#検査を何列ずつまとめるか)・[検査作業域の算出](transport/diffuse-cavity.md#幅を試さずに作業域を決める)・[累積和の再計算](transport/diffuse-cavity.md#累積和を保存せずに作り直す費用)・[累積和の間引き](transport/diffuse-cavity.md#累積和を何点おきに保存するか)・[端点和の共有](transport/diffuse-cavity.md#端点の再加算を隣のスレッドと共有する)・[環別の保存間隔](transport/diffuse-cavity.md#累積和の保存間隔を環別に決める)・[部分遮蔽の環区間](transport/diffuse-cavity.md#影の一部だけがかかる環を抜き出す)・[遮蔽表の直接構築](transport/diffuse-cavity.md#密な遮蔽表を作らずに区間端を求める)・[周期発光と影の畳み込み](transport/diffuse-cavity.md#発光が繰り返すときの影の畳み込み)・[異なる発光周期](transport/diffuse-cavity.md#環ごとに発光周期が異なるとき)・[周期別の逆変換](transport/diffuse-cavity.md#短い逆変換から全方位に戻す)

[カメラ側のガラスと粒子追跡の欠落経路](transport/specular-camera-paths.md)

[カメラ光路を共有した条件付き分割](transport/specular-camera-paths.md#共有したカメラ光路の先だけ複数回サンプリングする)

[屈折越しの環境光を方向で狙う](transport/specular-camera-paths.md#屈折越しの環境光を方向で狙う)

[平行板の屈折接続と面積ヤコビアン](transport/specular-camera-paths.md#平行板の屈折接続に必要な変換)

[発光円柱の中心輝度を全幅へ使えるか](transport/emitting-cylinder.md)

[調光と机上照度](optics/photometric-area-emitter.md#調光中に机上照度を再計算するには)・[配光と分光の光束](optics/photometric-area-emitter.md#配光と分光の光束を二重に掛けないためには)・[方位平均で失われる配光](optics/photometric-area-emitter.md#方位を平均すると何が失われるか)・[直達限定の対照](optics/photometric-area-emitter.md#直達限定の対照を置く)・[半影の時間積分](optics/photometric-area-emitter.md#半影の時間積分をどこで細かくするか)・[天空の領域内変化](optics/photometric-area-emitter.md#天空の領域内変化と光量比を分ける)・[方向別の必要倍率](optics/photometric-area-emitter.md#方向別の調光に必要な最大倍率)・[調光の限界](optics/photometric-area-emitter.md#二地点の照度比から調光の限界を求める)・[光路を固定した誤差下限](optics/photometric-area-emitter.md#光路を固定した誤差下限)・[吸収の中間値](optics/photometric-area-emitter.md#吸収の中間値を両端から見積もる)・[窓の交差項](optics/photometric-area-emitter.md#二領域の吸収変更を合成する)・[薄板の吸収表](optics/photometric-area-emitter.md#薄板の吸収表を共有する)・[窓の背景再計算](optics/photometric-area-emitter.md#窓を変えて背景を固定したときの誤差)・[窓面の通過領域](optics/photometric-area-emitter.md#窓面の通過領域と感度の識別)・[直達比の境界](optics/photometric-area-emitter.md#太陽円盤から直達照度比を挟む)・[時刻別の影響](optics/photometric-area-emitter.md#残差最大の時刻と補正を左右する時刻)・[日別制約の再利用](optics/photometric-area-emitter.md#日別制約の再利用と検証日の逆転)・[日別制約と劣勾配](optics/photometric-area-emitter.md#日別制約で係数探索を省く)・[背景の等方近似](optics/photometric-area-emitter.md#背景を等方とみなした受光補正)・[角度応答のモーメント](optics/photometric-area-emitter.md#受光器の角度応答を積分後に変える)・[直交受光面の再利用](optics/photometric-area-emitter.md#直交する二つの受光面を回す)・[日別の回帰集計](optics/photometric-area-emitter.md#日別検証で回帰の集計を再利用する)・[減光量の加重中央値](optics/photometric-area-emitter.md#減光量を加重中央値で求める)・[太陽近傍の集計](optics/photometric-area-emitter.md#太陽近傍だけを集計する条件)・[太陽反射の再利用](optics/photometric-area-emitter.md#太陽の強度を変えるときの反射光)・[受光方位の対称性](optics/photometric-area-emitter.md#受光方位の対称性と半影)・[天空の差分合成](optics/photometric-area-emitter.md#水平照度を保存した天空の差分合成)・[副像の同時検出](optics/photometric-area-emitter.md#副像の移動と検出閾値を分ける)・[副像の符号](optics/photometric-area-emitter.md#副像の位置を符号付きで扱う理由)・[天空の空マスク](optics/photometric-area-emitter.md#天空画像の外縁を変えても再描画が不要な場合)・[副像の判定](optics/photometric-area-emitter.md#放射方向の輝点を消してよいか)・[輝点の追跡](optics/photometric-area-emitter.md#輝点の追跡は何件に効いたか)・[太陽像の位置合わせ](optics/photometric-area-emitter.md#太陽像の探索範囲を狭めてよいか)・[太陽像の対称成分](optics/photometric-area-emitter.md#太陽像から対称なにじみをどれだけ引けるか)・[直達計の受入角](optics/photometric-area-emitter.md#直達計の開口角で天空を切れるか)・[低空の欠測](optics/photometric-area-emitter.md#低空の補間は室内照度に効くか)・[天空の領域分解](optics/photometric-area-emitter.md#天空の最大寄与と減光の効果は一致するか)・[天空補間の許容域](optics/photometric-area-emitter.md#天空補間の許容域を直接求める)・[積算窓の下限](optics/photometric-area-emitter.md#積算窓の探索を省ける条件)・[二光源の逆算](optics/photometric-area-emitter.md#二光源の逆算で片側の射影だけで済む条件)・[天空の近傍探索](optics/photometric-area-emitter.md#天空の近傍順位は再利用できるか)・[誤差の配分](optics/photometric-area-emitter.md#時間補正の改善を光路別に配分する)・[角度応答の反証](optics/photometric-area-emitter.md#近い入射角で角度応答を反証する)・[応答別の再集計](optics/photometric-area-emitter.md#受光光線を複数の応答で再集計する)・[受光面の回転](optics/photometric-area-emitter.md#受光面を回すと背景はどう変わるか)・[受光位置と遮光端](optics/photometric-area-emitter.md#受光位置と遮光端を別々に推定できるか)・[遮光と鏡面](optics/photometric-area-emitter.md#遮光で鏡面ピークはどこへ動くか)・[法線と帯の移動](optics/photometric-area-emitter.md#法線の傾きで明るい帯はどれだけ動くか)・[等方入射の反射率](optics/photometric-area-emitter.md#等方入射の反射率が同じなら映り込みも合うか)・[机の光沢と照度](optics/photometric-area-emitter.md#机の光沢と照度は同時に改善するか)・[測定矩形のずれ](optics/photometric-area-emitter.md#測定矩形のずれで明暗比はどこまで動くか)・[明暗比の限界](optics/photometric-area-emitter.md#明暗比の限界を端点で調べる)・[日射収支と露出](optics/photometric-area-emitter.md#日射収支と露出をどう切り分けるか)・[天空画像と分平均](optics/photometric-area-emitter.md#天空画像で前後の分平均を選べるか)・[昼光の相関と絶対照度](optics/photometric-area-emitter.md#昼光の時間変化が合うと絶対照度も合うか)・[天空HDRの規格化](optics/photometric-area-emitter.md#天空hdrから方向と光量を分ける)・[直射と天空の倍率](optics/photometric-area-emitter.md#直射と天空の倍率を二回の追跡で比較する)・[天空の分光保存](optics/photometric-area-emitter.md#天空の高度別の色を水平面で保存する)・[測光器の直射欠落](optics/photometric-area-emitter.md#測光器が太陽を拾わない場合の検算)・[太陽の半影と時間平均](optics/photometric-area-emitter.md#太陽の半影と時間平均を分ける)・[半影と受光面](optics/photometric-area-emitter.md#半影で受光面を点に縮められるか)・[写真からの寸法推定](optics/photometric-area-emitter.md#窓の写真から測光位置を決められるか)・[HDRと露出](optics/photometric-area-emitter.md#実写hdrと露出を分ける)・[直射逆算](optics/photometric-area-emitter.md#奥の席から直射を逆算する)・[光量の限界](optics/photometric-area-emitter.md#光量で届く範囲)・[影と時計](optics/photometric-area-emitter.md#影と気象を別々に動かす)・[受光角の走査](optics/photometric-area-emitter.md#受光角を変えるときの方向和)・[天板の多重反射](optics/photometric-area-emitter.md#天板を黒くして反射を分離する)・[受光器の縁](optics/photometric-area-emitter.md#受光器の縁は天空も遮る)・[二重の遮蔽](optics/photometric-area-emitter.md#窓と側板の影を掛けてよいか)・[円帯の積分](optics/photometric-area-emitter.md#二つの縦辺を円帯で積分する)・[上下端の積分](optics/photometric-area-emitter.md#窓の上下端を加える)・[屋外反射の重複](optics/photometric-area-emitter.md#地面と建物の反射を二重に数えない)・[窓外の領域評価](optics/photometric-area-emitter.md#窓外の反射率と採点領域)・[葉と窓](optics/photometric-area-emitter.md#葉の透過と窓の反射)・[管の遮蔽判定](optics/photometric-area-emitter.md#平行な管の中央で遮蔽判定を省く条件)・[出射位置と方向の相関](optics/photometric-area-emitter.md#出射位置と方向を別々に保存すると何が消えるか)・[蛍光管の端部減光](optics/photometric-area-emitter.md#蛍光管の端部減光を二つの照度曲線で動かす)・[絶対分光と配光の正規化](optics/photometric-area-emitter.md#絶対分光と配光の正規化)

[無吸収ガラス板の二つの界面](optics/photometric-area-emitter.md#無吸収ガラス板の二つの界面をどうまとめるか)・[側面と全反射](optics/photometric-area-emitter.md#側面があるとき何回で追跡を打ち切れるか)・[交差回数の数え方](optics/photometric-area-emitter.md#適応終了で省いた交差探索をどう数えるか)・[全反射のキュー](optics/photometric-area-emitter.md#全反射の長い枝だけをキューに移すと何が減るか)・[空きレーンの補充](optics/photometric-area-emitter.md#長い全反射を残したまま空いたレーンを使えるか)

[点スポットの投影テクスチャと中心の標本](optics/photometric-area-emitter.md#点スポットの投影テクスチャでは中心を標本に置けるか)

[フィラメントの再交差と光束](optics/photometric-area-emitter.md#巻いたフィラメントの再交差を省いてよいか)

[光源別と散乱回数別の分光パス](transport/spectral-path-states.md#光源別と散乱回数別の分光パスを差分で作れるか)・[蛍光面の励起と三刺激値](transport/spectral-path-states.md#蛍光面の励起をいつ三刺激値に縮めるか)


| 分野 | ノート |
|---|---|
| 光輸送 | [同じ白の照明を2通り描くとき、レイは2倍必要か](transport/spectral-path-states.md)・[固体の出口で無散乱透過を先に積分できるか](transport/spectral-path-states.md#固体の出口で無散乱透過を先に積分できるか)・[光源のゼロ色成分と単位白基底](transport/spectral-path-states.md#消えている色成分は描画後に戻せるか)・[環境光の直接蓄積](transport/spectral-path-states.md#明るい光源を引けば残りの環境光を保存できるか)・[消灯レイヤーの読込](transport/spectral-path-states.md#消灯中の光源レイヤーは毎フレーム読む必要があるか)・[訪問回数の検索](transport/spectral-path-states.md#同じ訪問回数を辞書なしで見つける)・[深い反射の測定](transport/spectral-path-states.md#深い反射の小さな寄与を測る) |
| 光輸送 | [非遮蔽の直接光を足して、影だけ補正できるか](transport/visibility-control-variate.md) |
| 光輸送 | [深い反射のパイロットで寄与が出なかったら](transport/mlmc-pilot-zero.md) |
| 光輸送 | [Sobol列とブラウン運動の順序](transport/sobol-bridge.md) |
| 光輸送 | [多重散乱のトレース推定で既知のバウンスを省けるか](transport/trace-control-variate.md) |
| 光輸送 | [遮蔽物ごとの可視率を掛けられるか](transport/overlapping-visibility.md)・[四隅と影の凸性](transport/overlapping-visibility.md#四隅が影なら中央の判定を省けるか) |
| 光輸送 | [可視性マスクの余裕は何フレーム使えるか](transport/temporal-visibility-margin.md) |
| 光輸送 | [零初期化した誘導場はいつ全方向を選べるか](transport/jacobi-guide-support.md) |
| 光輸送 | [影レイを確率で省くと、誤差とレイ数はどう変わる？](transport/shadow-roulette.md)・[光源側の透過率表](transport/shadow-roulette.md#光源側から読む透過率表はどこで打ち切れるか)・[占有表のビット列と軸分解](transport/shadow-roulette.md#占有表をビット列や二つの軸に縮められるか)・[影の矩形を束ねると何が減るか](transport/shadow-roulette.md#影の矩形を束ねると何が減るか)・[影の履歴を確率に直す](transport/shadow-roulette.md#影の履歴を確率に直す)・[影の予測と定数の比較](transport/shadow-roulette.md#影の予測はいつ定数より有利か)・[光源と影レイの終点誤差](transport/shadow-roulette.md#影レイの終点を少し縮めても光源に当たるのはなぜか)・[終端と空領域でのレイ省略](transport/shadow-roulette.md#最後の反射レイは光源の抽選で代用できるか)・[照度の遅延集約](transport/shadow-roulette.md#光源を分けた後の書き込みをまとめる)・[影の重複と格子上の接触](transport/shadow-roulette.md#重なる影を一度だけ数えるには)・[影の端点の丸め](transport/shadow-roulette.md#影の端点を丸めても床関数を変えずに済むか)・[影の再検査と折り返し](transport/shadow-roulette.md#光源を一行ごとに折り返すと影の探索は減るか)・[投影矩形の平均枚数](transport/shadow-roulette.md#投影矩形の面積を足せば影の重なりが分かるか)・[行ごとの影候補数](transport/shadow-roulette.md#影の候補が最も多い行をどう数えるか)・[光源の横移動と差分更新](transport/shadow-roulette.md#光源を横に動かしても再利用できる統計は何か)・[三角形の影を一列にまとめる](transport/shadow-roulette.md#斜めの三角形が隠す光源点も一列にまとまるか)・[商を丸める前の半単位](transport/shadow-roulette.md#分子に半単位を足してから割るのはなぜか)・[光量と点数の格納](transport/shadow-roulette.md#部分和に可視点数を同居させられるか)・[抽選表の丸め](transport/shadow-roulette.md#抽選表を小さくすると影の平均はどれだけ動くか)・[抽選後の確率丸め](transport/shadow-roulette.md#抽選した後の確率丸めにもう一つ乱数が要るか)・[負の照度を防ぐ](transport/shadow-roulette.md#負の照度を出さずに影の平均を保つには)・[分岐をそろえる抽選](transport/shadow-roulette.md#レイを減らす抽選と分岐をそろえる抽選) |
| 光輸送 | [光源の重要度で経路を打ち切ると何が変わる？](transport/guided-roulette.md)・[生存率の下限](transport/guided-roulette.md#生存率の下限はどこまで重みを抑えるか)・[乱数共有と縞](transport/guided-roulette.md#乱数共有の境界に縞が出たか)・[材質と深度の比較](transport/guided-roulette.md#材質が異なる参照に対して深度を増やすべきか)・[深度と局所誤差](transport/guided-roulette.md#全画面で小さい打ち切り誤差をどう見つけるか)・[室内の経路削減](transport/guided-roulette.md#毛束を追加した室内でレイは何本減るか)・[間接光の間引き](transport/guided-roulette.md#直接照明の標本数を保って間接光だけ減らせるか)・[影レイと時間](transport/guided-roulette.md#影レイをさらに減らすと速くなるか)・[反射率と標本配分](transport/guided-roulette.md#反射率で間接光の標本を配れるか)・[予備描画の費用](transport/guided-roulette.md#予備描画の費用を何回で回収できるか)・[予備画像を1枚に減らす](transport/guided-roulette.md#予備画像を1枚に減らせるか)・[GPU内での配分](transport/guided-roulette.md#予備画像をgpu内に残すと何が省けるか) |
| 光輸送 | [影を調べる前に、直接光の寄与をどこまで抑えられる？](transport/shadow-contribution-bound.md) |
| 光輸送 | [高さ上界と空の XZ 格子で影判定を省ける条件](transport/shadow-empty-prefix.md)・[遮蔽板の探索費](transport/shadow-empty-prefix.md#影を遮る板の探索費は何枚で戻るか) |
| 光輸送 | [BVH の箱を量子化するとき、交差を取りこぼさないには？](transport/quantized-bvh.md)・[探索方式の試し描き](transport/quantized-bvh.md#探索方式を試し描きで選ぶと何枚で元が取れるか)・[暫定1位の再計測](transport/quantized-bvh.md#候補を減らした後になぜ再計測するか)・[往路だけの画像転送](transport/quantized-bvh.md#往復の試し描きで何回画像を戻す必要があるか)・[GPUで超過数を集計](transport/quantized-bvh.md#99パーセンタイルの合否だけなら全画素を戻す必要はあるか)・[試し描きから参照画像を作る](transport/quantized-bvh.md#参照画像を試し描きの続きから作れるか)・[候補画像の再利用](transport/quantized-bvh.md#候補画像はいつ保存するか)・[比較順と試行数](transport/quantized-bvh.md#二方式の比較は何回まで減らせるか)・[参照を描かない領域の誤差](transport/quantized-bvh.md#参照を描かない画素の誤差差分は縛れるか)・[タイル列の作り方](transport/quantized-bvh.md#全画面の早期終了とタイル列の違い)・[二種類のレイの同時集計](transport/quantized-bvh.md#影と継続の両方を出す光路を一度で数える)・[キュー選定の償却](transport/quantized-bvh.md#キュー選定は何枚で元が取れるか)・[枝の一括除外](transport/quantized-bvh.md#枝を丸ごと落とすと三角形の検査も減るか)・[三角形の占有マスク](transport/quantized-bvh.md#三角形の空き領域を覚えると速くなるか)・[128 Bと形状検査数](transport/quantized-bvh.md#128バイトにすると形状検査はどれだけ増えるか)・[内部ノードの整列と先読み](transport/quantized-bvh.md#内部ノードを詰めると読むラインも減るか)・[葉の圧縮](transport/quantized-bvh.md#葉の外積を保存する価値はあるか)・[レイのまとまり予測](transport/quantized-bvh.md#直前の束で節の共有を予測できるか)・[一次レイ4本の充足率](transport/quantized-bvh.md#一次レイを4本束ねる余地はどれだけあるか)・[最近の候補だけ再交差する落とし穴](transport/quantized-bvh.md#最も近い候補だけ倍精度で調べ直せば十分か) |
| 光輸送 | [BVH構築時に境界をキャッシュする時間・メモリ交換](transport/bvh-build-cache.md)・[分割描画でのシーン再利用](transport/bvh-build-cache.md#分割描画で同じシーンを何回読み込むか) |
| 光輸送 | [空のビンをまたぐ分割候補](transport/quantized-bvh.md#空のビンをまたぐ分割候補は何回調べるか)・[葉の移動と丸めの余白](transport/quantized-bvh.md#葉だけを動かすと丸めの余白が積み重なるか) |
| 光輸送 | [動く形状の検査を記録して経路を再利用する](transport/temporal-visibility-margin.md#動く形状に当たらなかった経路を保存してよいか)・[遠くの小さな球に接線で当たったように見える理由](transport/small-sphere-intersection.md) |
| 光輸送 | [原点を丸めると交差を失う例](transport/quantized-bvh.md#箱の判定で引き算の後に余裕を足せば十分か)・[SIMD の組数と節の訪問数](transport/quantized-bvh.md#simd-の組数を減らすと節の訪問が増える理由) |
| 光輸送 | [クラスタ化した加速構造は何回使うと得か](transport/clustered-as-cost.md)・[三角形の入力を減らすと何が軽くなるか](transport/clustered-as-cost.md#三角形の入力を減らすと何が軽くなるか)・[縮退枠の削減と画素差](transport/clustered-as-cost.md#何画素変わったかも見る) |
| 光輸送 | [ガウス積分に可視性の段差があるとき、境界で分けられるか](transport/gaussian-visibility-quadrature.md) |
| 光輸送 | [画面の一部だけ描くと、何を節約できる？](transport/render-region.md) |
| 光輸送 | [全体 fallback を先に検出すると、破棄する G-buffer を作らずに済むか](transport/hybrid-primary-preflight.md)・[構築後の圧縮](transport/hybrid-primary-preflight.md#構築した後に圧縮すれば交差は変わるか)・[BVHと探索待ち](transport/hybrid-primary-preflight.md#小さいbvhなら探索待ちも減るか)・[予約の半減](transport/hybrid-primary-preflight.md#予約を半減すると遅延も減るか)・[リストの省略](transport/hybrid-primary-preflight.md#全タイルを処理するならリストは必要か)・[タイル番号のキュー](transport/hybrid-primary-preflight.md#経路の代わりにタイル番号を渡すとどうなるか)・[GPU駆動キューの費用](transport/hybrid-primary-preflight.md#gpuが次の仕事量を決めても遅くなるのはなぜか)・[箱の重なりの削減](transport/hybrid-primary-preflight.md#箱の重なりを減らすと単一blasに勝てるか)・[重心で分割するBLAS](transport/hybrid-primary-preflight.md#重心で分けると探索は軽くなるか)・[探索上限と構築時間](transport/hybrid-primary-preflight.md#探索上限と構築時間は描画時間に効くか)・[レジスタ数と描画時間](transport/hybrid-primary-preflight.md#レジスタが減ると深い光路でも速いか)・[特殊化の画質条件](transport/hybrid-primary-preflight.md#特殊化で画像が少し違うときの採用条件)・[選択費の回収枚数](transport/hybrid-primary-preflight.md#選ぶ時間を何枚で取り戻せるか)・[探索コードとレイ数](transport/hybrid-primary-preflight.md#探索コードをまとめるとレイは減るか)・[レジスタとスピル](transport/hybrid-primary-preflight.md#レジスタが増えるとスピルも増えるか)・[交差結果の余り8ビット](transport/hybrid-primary-preflight.md#交差結果の余り8ビットで何を省けるか)・[撮像面シフト](transport/hybrid-primary-preflight.md#撮像面をずらしたときにどの一次レイを省けるか)・[視差と視点の再訪](transport/hybrid-primary-preflight.md#視差があるときに何を再利用できるか)・[初見の視点と奥行き上界](transport/hybrid-primary-preflight.md#初めて通る視点でも探索を省けるか)・[頂点の配置と二次レイ](transport/hybrid-primary-preflight.md#頂点の配置だけで二次レイは速くなるか)・[固定視点と一次可視性](transport/hybrid-primary-preflight.md#同じ視点なら一次可視性も同じか)・[間接光の再利用と有効標本数](transport/hybrid-primary-preflight.md#間接光の平均を使い回すと標本数はどうなるか)・[自己交差回避と吸収距離](transport/hybrid-primary-preflight.md#自己交差を避けると吸収距離まで短くなるか)・[吸収の生存抽選と確定重み](transport/hybrid-primary-preflight.md#吸収だけの区間で乱数を使う必要はあるか) |
| 光輸送 | [三線形セルの光学深さを2点で求めるには](transport/trilinear-optical-depth.md)・[均質な霧と格子の省略](transport/trilinear-optical-depth.md#均質な霧にも格子が必要か)・[疎格子の保存量](transport/trilinear-optical-depth.md#疎な密度場なら格子の保存量も減るか)・[列積分の共有とセル途中の終点](transport/trilinear-optical-depth.md#平行な光線の列積分を隣の画素と共有できるか)・[空セルの透過率](transport/trilinear-optical-depth.md#空のセルにも頭上の透過率を保存する理由) |
| 光輸送 | [中点則の外挿で積分の主誤差を消すには](transport/quadrature-extrapolation.md) |
| 光輸送 | [周期位相は三角関数の前に剰余へ縮約できるか](transport/periodic-phase-fp32.md) |
| 光輸送 | [層の多重散乱を反射・透過の合成に移す](transport/layer-doubling.md) |
| 光輸送 | [鏡を動かしていないのに映り込みが滑るのはなぜか](transport/mirror-reprojection.md)・[履歴重みの集計容量](transport/mirror-reprojection.md#履歴の重みを選ぶのに何色分の記憶が要るか)・[光量変化と再利用](transport/mirror-reprojection.md#光量が半分になったとき過去を何枚使えるか)・[中心レイと細線の見落とし](transport/mirror-reprojection.md#鏡に映る細線を中心レイだけで見つけられるか)・[予備レイの損益分岐](transport/mirror-reprojection.md#細線を探す予備レイが割に合う条件) |
| 光輸送 | [ボリューム散乱の角度積分は掛け算になるか](transport/hg-spherical-harmonics.md) |
| 光輸送 | [媒質の透過率は平均密度から不偏に求まるか](transport/transmittance-jackknife.md)・[既知の消散を引く場合](transport/transmittance-jackknife.md#既知の消散を引くと何回の密度評価を省けるか) |
| 光輸送 | [三角形と環境マップを同じ立体角密度で比べるには？](transport/light-measures.md)・[空の明るい方向と面の余弦を混ぜると何を抑えられるか](transport/light-measures.md#空の明るい方向と面の余弦を混ぜると何を抑えられるか)・[深さを制限した最後の交点でもMISを使うか](transport/light-measures.md#深さを制限した最後の交点でもmisを使うか)・[材質調整と間接光の費用](transport/light-measures.md#材質を直す費用を間接光で補えるか)・[直接光と間接光の相殺](transport/light-measures.md#合成が近ければ直接光も合っているか)・[天井と発光体の分離](transport/light-measures.md#天井の明るさに発光体を含めるか)・[画素圧縮の費用](transport/light-measures.md#画素を詰めた分だけ速くなるか)・[木目勾配と光源抽選](transport/light-measures.md#木目の向きと光源抽選の計算をどこに移すか)・[間接光とノイズの中心値](transport/light-measures.md#ノイズの中心値で間接光を近似すると何が減るか)・[窓とカメラ可視性](transport/light-measures.md#窓の外の発光面をカメラに見せるか)・[直進透過とMIS](transport/light-measures.md#直進する窓の透過でもmisをリセットするか)・[ガラス通過後のMIS重み](transport/light-measures.md#ガラスを通った後も直前のmis重みを掛けるか)・[屈折方向の重点抽選](transport/light-measures.md#屈折の近似をサンプル方向だけに使えるか)・[全反射と光路別ノイズ](transport/light-measures.md#全反射を含む光路のノイズを分けるには)・[適応標本数とMIS](transport/light-measures.md#標本数を変えたときのmis)・[輪郭に沿った追加標本](transport/light-measures.md#輪郭を詰めると何が節約できるか)・[全景と局所の分散配分](transport/light-measures.md#全景と局所の標本を全部混ぜるほうがよいか)・[光路別の共分散](transport/light-measures.md#光路ごとの分散を足してよいか)・[天空光の区画と透過率](transport/light-measures.md#空を区画にまとめて透過率を一度だけ調べてよいか)・[無効な反射方向を再抽選するとき、PDFに何を入れる？](transport/invalid-reflection-resampling.md) |
| 光輸送 | [光源の選択を精密にすると、同じ時間で画像の誤差は減る？](transport/light-selection-cost.md)・[光源木の子番号](transport/light-selection-cost.md#光源木の子番号を読み直す必要はあるか)・[深度別コードの切替](transport/light-selection-cost.md#深度でコードを変えるとどの段が遅くなるか)・[影レイの終点分類](transport/light-selection-cost.md#影レイは終点を知っていれば速く並べられるか)・[終端レイの光源境界箱](transport/light-selection-cost.md#最後のレイが光源に届かないと分かれば何を省けるか)・[全灯のMIS推定量の間引き](transport/light-selection-cost.md#全灯のmis推定量を後から間引く場合)・[黒色の面光源で影レイを省く](transport/light-selection-cost.md#黒色の面光源を選んだとき影レイを省けるか)・[透明な発光面と影リンク](transport/light-selection-cost.md#透明な発光面と影リンクを同時に判定するには)・[照明の側壁](transport/light-selection-cost.md#照明の側壁だけで影を決められるか)・[一灯一点の影判定](transport/light-selection-cost.md#一灯一点のとき影の判定で何が消えるか)・[未指定光源のリンク表](transport/light-selection-cost.md#リンクの指定がない光源にもビットが必要か) |
| 光輸送 | [多数の点光源から一本だけ影を調べてよい理由は？](transport/reservoir-di.md)・[瞳の対向点の抽選](transport/reservoir-di.md#瞳の対向点を一組として抽選できるか)・[相関した二候補の影](transport/reservoir-di.md#光源を二回引くとき乱数を共有できるか)・[半径付き点光源の抽選](transport/reservoir-di.md#半径付き点光源を円盤で近似するとき中心距離だけでよいか)・[相互に代表を使う費用](transport/reservoir-di.md#相互に代表を使えば合流も速くなるか) |
| 光輸送 | [GPU で光源候補や経路キューを共有すると何が減る？](transport/wavefront.md)・[4列の予約をまとめる](transport/wavefront.md#4列の予約を整数1個でまとめられるか)・[焦点外の近傍](transport/wavefront.md#焦点外の近傍を何度解決するか)・[4フレームと48標本](transport/wavefront.md#12標本の4フレームは48標本と同じか)・[再接続の成功率と母数](transport/wavefront.md#再接続の成功率が高ければ速くなるか)・[影の時間と計測費](transport/wavefront.md#影の時間を半分にすれば目標に届くか)・[円筒断面の射影](transport/wavefront.md#円筒の箱は全方向に半径だけ広げる必要があるか)・[毛髪の代理三角形とAABB](transport/wavefront.md#毛髪の代理三角形を減らすと何が変わるか)・[待機中のメモリ予算](transport/wavefront.md#待機中のメモリ予算で退避を判定できるか)・[原画像とミップの重複](transport/wavefront.md#原画像とミップの先頭を両方保存する必要はあるか)・[BLAS保存の償却](transport/wavefront.md#blasを保存すれば二回目から必ず速いか)・[静的データの転送と光源選択](transport/wavefront.md#光源の木を測る前にデータの置き場所をそろえたか)・[一次レイの精度と光路圧縮](transport/wavefront.md#一次レイを丸めずに光路を圧縮できるか)・[交差情報と影レイの領域共有](transport/wavefront.md#交差情報と影レイの領域を共有できるか)・[未収束画素の圧縮](transport/wavefront.md#未収束画素の圧縮だけで何秒減ったか)・[CPU のパケットと GPU のキュー](transport/wavefront.md#cpu-のパケットと-gpu-のキューは同じ最適化ではない)・[画素内の標本を分担する](transport/wavefront.md#同じ画素の標本を複数スレッドに分けると何が減るか)・[影レイの空き枠](transport/wavefront.md#影レイを画素ごとにまとめると何枠余るか)・[近傍の読み出し共有](transport/wavefront.md#隣のレーンは隣の画素を読んだか) |
| 光輸送 | [同じ陰影のレイを並べ替えれば、描画は必ず速くなるか？](transport/shader-reordering.md)・[材質別キュー](transport/shader-reordering.md#材質ごとにキューを増やすと何が増えるか)・[シーンに応じた特殊化](transport/shader-reordering.md#レイの順序を保ったまま分岐を減らせるか)・[パイプラインの保存](transport/shader-reordering.md#パイプラインを保存すれば再起動が速くなるか) |
| 光輸送 | [大きなOBJを面の順序を保って並列に読む](transport/parallel-obj.md) |
| 光輸送 | [小さな発光球を直接狙うと、何回の空振りを省けるか？](transport/sphere-light-mis.md) |
| 光輸送 | [フォトンの射出範囲を絞ると何を節約できるか](transport/photon-footprint.md) |
| 光輸送 | [多重散乱のオクターブ近似を足すと、見た目はどれだけ変わる？](transport/multiple-scattering.md)・[乳白球の分光輸送](transport/multiple-scattering.md#乳白球の分光輸送) |
| 光輸送 | [海辺の霞を描くとき、何を重ねると二重に数える？](transport/atmosphere.md) |
| 光輸送 | [明るい方向にレイを増やすとき、なぜ学習値も確率で割るのか？](transport/path-guiding.md)・[塗膜の選択率を共有する](transport/path-guiding.md#塗膜を選ぶ確率は何回予測するか) |
| 光輸送 | [間接光の経路を隣の画素につなぐと、なぜ距離の補正が要るのか？](transport/reconnect-gi.md)・[画素の投影面積](transport/reconnect-gi.md#画素の投影面積で再接続を選べるか)・[鏡とガラスの経路](transport/reconnect-gi.md#鏡やガラスでも隣の経路をつなげるか)・[間接光の半精度化](transport/reconnect-gi.md#半精度にすると履歴全体も半分になるか)・[視点の移動方向と再利用](transport/reconnect-gi.md#視点を同じ距離だけ動かせば同じだけ再利用できるか) |
| 光輸送 | [間接光を近くの点で共有すると、どこから損になる？](transport/surface-probes.md) |
| 光輸送 | [標本数と画素内サンプリング](transport/sampling.md)・[間接光だけ更新を休むとき](transport/sampling.md#間接光だけ更新を休むとき平均の分母はどうするか)・[二枚の試し描き](transport/sampling.md#二枚の試し描きから何を見積もれるか)・[光源の行を区切る](transport/sampling.md#光源の行をどこで区切るか)・[規則格子が市松模様を見落とすとき](transport/sampling.md#規則格子が市松模様を見落とすとき)・[器具変更と抽選](transport/sampling.md#器具を追加したら抽選表を見直す)・[瓶の反射と画素配分](transport/sampling.md#細い鏡面像を追う計算はどこに配るか)・[交点別の抽選費](transport/sampling.md#初回交点で抽選表を切り替える費用)・[光源抽選と時間](transport/sampling.md#同時間の改善は光源抽選だけの効果か)・[分割描画の重み](transport/sampling.md#gpuの描画を分割したら何を足すか)・[ノート内の案内](transport/sampling.md#このノートの案内)・[影の再検査期限](transport/shadow-expiry.md)・[予測と先払いの上限](transport/shadow-expiry.md#影の需要予測にいくら先払いしてよいか)・[最適費の下界と回収回数](transport/shadow-expiry.md#予測の先払いを最適費の下界に連動させる)・[残余網の共有](transport/shadow-expiry.md#同じ残余網をページ単位で共有するとき)・[変更ページの整列](transport/shadow-expiry.md#全版を展開せずに変更ページを並べる)・[ページの解放時期](transport/shadow-expiry.md#最後の利用者が消えたページをいつ返すか)・[予測と退避](transport/shadow-expiry.md#予測した保存を諦める条件)・[便の起動費](transport/shadow-expiry.md#同じ便の最後の一枚を残す価値)・[二段処理](transport/shadow-expiry.md#便を分けた方が早く終わる条件)・[探索停止](transport/shadow-expiry.md#便の分割を探す前に止められるか)・[方式の選択費](transport/shadow-expiry.md#方式を選ぶ費用も予算に含める)・[再選択の間隔](transport/shadow-expiry.md#同じ方式を何フレーム使うか)・[他方式の費用](transport/shadow-expiry.md#他方式を試さずに分かる費用)・[勝率と平均時間](transport/shadow-expiry.md#gpuで勝つ回数と平均時間)・[最速から5%以内](transport/shadow-expiry.md#最速から5以内でよければどこで測定を止めるか)・[長い停止](transport/shadow-expiry.md#長い停止も平均に入れる)・[未観測分](transport/shadow-expiry.md#未観測の停止を平均にいくら見込むか)・[待ち行列](transport/shadow-expiry.md#キューが空なら次の計測は独立か)・[交差試験](transport/shadow-expiry.md#同じ方式を続けて測る費用)・[順序と裾](transport/shadow-expiry.md#順序を入れ替えたら隠れる待ち時間)・[基準カーネル](transport/shadow-expiry.md#基準カーネルで取り除ける待ち時間)・[欠測した停止](transport/shadow-expiry.md#欠測した停止を低ランク補完で見つけられるか)・[区間計測](transport/shadow-expiry.md#区間の合計で何が分かるか)・[計時幅と順位](transport/shadow-expiry.md#計時幅を変えると速さの順位が逆転する理由)・[遅れの見逃し](transport/shadow-expiry.md#平常値を追従させすぎると持続的な遅れを見失う)・[遅れの開始位置](transport/shadow-expiry.md#区間の途中で遅くなると基準を固定しても見逃す)・[基準の更新保留](transport/shadow-expiry.md#基準の更新を一区間待つ)・[時間の変化](transport/shadow-expiry.md#平坦な時間で説明できるか)・[他方式の中央値](transport/shadow-expiry.md#三つの方式の中央値で共通の待ちを引くとき)・[倍率と加算](transport/shadow-expiry.md#同じ速さの対照を増やすと倍率と加算を見分けられるか)・[時間比の履歴](transport/shadow-expiry.md#時間比を履歴ごとに作ってから中央値を取る理由)・[無作為な点検](transport/shadow-expiry.md#省いた計時を無作為に点検する)・[点検の費用配分](transport/shadow-expiry.md#点検を高額な候補に集中する)・[点検率と記録量](transport/shadow-expiry.md#点検率の下限と記録量)・[再実行の時間上限](transport/shadow-expiry.md#再実行を一件ずつ測らずに合計を抑えられるか)・[隣のタイマーの利用](transport/shadow-expiry.md#隣のタイマーで再実行を囲めるか)・[点検基準の分位点](transport/shadow-expiry.md#点検の基準は中央値でよいか)・[負荷変化後の中央値](transport/shadow-expiry.md#負荷変化後の中央値を何回で信用できるか)・[不足履歴の読取り](transport/shadow-expiry.md#履歴の不足分を全方式で読む必要があるか)・[待機中の点検](transport/shadow-expiry.md#待機中の点検も数えられるか)・[締切と点検](transport/shadow-expiry.md#最後の機会まで点検を待てるか)・[最速候補の保護](transport/shadow-expiry.md#最速候補だけ毎回測れば十分か)・[復元結果の共有](transport/shadow-expiry.md#最後の復元結果を再利用できるか)・[異なる要求の重複除去](transport/shadow-expiry.md#異なる要求の中で同じ版をまとめる)・[送受信領域の共有](transport/shadow-expiry.md#送信と読戻しは同じ領域を使えるか)・[循環面の配分](transport/shadow-expiry.md#循環する面は同じ大きさがよいか)・[直前方式の均等化](transport/shadow-expiry.md#直前に実行した方式も均等にするには)・[比較候補の間引き](transport/shadow-expiry.md#比較候補の計測を間引くとき何を上から抑えるか)・[監査を省ける期間](transport/shadow-expiry.md#監査を一度省けたら次も省けるか)・[監査証明の除算](transport/shadow-expiry.md#監査証明の除算を後回しにできるか)・[未確定の補正と監査](transport/shadow-expiry.md#未確定の補正を残したまま判断できるか)・[三候補の一括判定](transport/shadow-expiry.md#三候補の監査を一つの整数で判定できるか)・[監査乱数の先読み](transport/shadow-expiry.md#監査の乱数は先にまとめて取れるか)・[五基準の補正](transport/shadow-expiry.md#五つの補正を一度の比較で省けるか)・[三候補の個別省略](transport/shadow-expiry.md#三候補の補正を個別に省く利点)・[終了までの休止](transport/shadow-expiry.md#終了まで下限を改善できない基準)・[休止検査の予約](transport/shadow-expiry.md#次の休止検査をいつ予約するか)・[強制監査と休止](transport/shadow-expiry.md#次の強制監査で休止条件が緩む理由)・[比較の停止と再開](transport/shadow-expiry.md#比較用の復元を止めて再開する条件)・[窓末の認証と省略](transport/shadow-expiry.md#窓末の認証を決める最後の省略)・[余裕と認証の逆転](transport/shadow-expiry.md#余裕を増やすと認証が減る場合)・[省略と認証損失](transport/shadow-expiry.md#省略で認証を失ったかを見分ける)・[窓と累積の共同比較](transport/shadow-expiry.md#窓ごとの比較と累積比較を同時に保つ)・[窓末の余裕解除](transport/shadow-expiry.md#窓末だけ比較の余裕を解除できるか)・[次の窓への影響](transport/shadow-expiry.md#最後の比較を省くと次の窓で何が変わるか)・[窓末の再解除](transport/shadow-expiry.md#窓末の再解除に必要な余裕)・[省略の影響が確定する時点](transport/shadow-expiry.md#比較を省いた影響が取り返せなくなる時点)・[件数上限](transport/shadow-expiry.md#比較の省略件数に上限を置く)・[待ちの集中](transport/shadow-expiry.md#長い窓を何回の呼び出しで説明できるか)・[CPU時計の差](transport/shadow-expiry.md#cpu時計の差を待ち時間に換算できるか)・[遅延後の計測](transport/shadow-expiry.md#同期遅延を見てから時計を読む)・[待機方式の比較](transport/shadow-expiry.md#待機方式の差とイベント記録の費用)・[交互計測と実時刻](transport/shadow-expiry.md#交互計測で順番と実時刻がずれる)・[共通負荷の上限](transport/shadow-expiry.md#共通負荷を引き過ぎない順位判定)・[全変動で決まる負荷差](transport/shadow-expiry.md#全変動だけで最悪の負荷差が決まる場合)・[比率の早期判定](transport/shadow-expiry.md#最速から数パーセント以内かを早く判定する)・[許容率の共有](transport/shadow-expiry.md#許容率を変えても使える判定)・[窓ごとの途中判定](transport/shadow-expiry.md#途中までの窓で判定を終える)・[再利用できる幅](transport/shadow-expiry.md#次の許容率でも消える幅)・[判定器の起動費](transport/shadow-expiry.md#判定器の起動費を回収する)・[待ち時間の並び](transport/shadow-expiry.md#待ち時間の並びを残す理由)・[保存と負荷](transport/shadow-expiry.md#保存が後の負荷を変えるとき)・[分位点と絶対基準](transport/shadow-expiry.md#遅延を必ず記録する分位点の使い方)・[上位ログの降格](transport/shadow-expiry.md#上位から外れたログをコピーせず残す)・[文字列への変換時期](transport/shadow-expiry.md#詳細ログをいつ文字列にするか)・[時刻の上位バイト](transport/shadow-expiry.md#時刻の上位バイトをまとめる理由)・[圧縮前の長さ](transport/shadow-expiry.md#圧縮前の長さで戻す条件)・[列分割の損益](transport/shadow-expiry.md#詳細ログの列を分ける損益分岐)・[上書きと集計](transport/shadow-expiry.md#上書きされた枠の集計を省く)・[整数時間の加算](transport/shadow-expiry.md#時間の合計を浮動小数で厳密に取る条件)・[保存の切替時刻](transport/shadow-expiry.md#保存した影の証明をいつ手放すか)・[全保存の位置](transport/shadow-expiry.md#残余網の全保存位置を祖先だけから選んでよいか)・[分岐の差分復元](transport/shadow-expiry.md#分岐した影の証明計画を差分で戻す)・[価格とカットの再利用](transport/shadow-expiry.md#影の証明を残す価格を変えても同じカットを使えるか)・[不可避な再生成](transport/shadow-expiry.md#影の証明を必ず作り直す時点を探す)・[子の費用表の読出](transport/shadow-expiry.md#子の費用表を読む前に候補を落とせるか)・[同じ状態への再到達](transport/shadow-expiry.md#影の証明計画で同じ状態に二度届いたら)・[今の保持状態と操作](transport/shadow-expiry.md#今の保持状態でどの操作を省けるか)・[証明の組の交換](transport/shadow-expiry.md#依存する証明は組で入れ替える)・[証明の保持履歴](transport/shadow-expiry.md#同じ枚数の証明を持つ履歴をまとめられるか)・[影の証明の境界](transport/shadow-expiry.md#影の証明を一つの出力にまとめられる条件)・[証明の一時領域](transport/shadow-expiry.md#証明を作り直しても収まらない場合)・[証明の再実行を省く](transport/shadow-expiry.md#採用した証明をもう一度計算する必要はあるか)・[時間分割の分枝限定](transport/shadow-expiry.md#最適な時間分割を探す費用も省けるか)・[時間分割の停止条件](transport/shadow-expiry.md#時間片をもう一度割るか)・[切替時刻の計算を省く](transport/shadow-expiry.md#影の切替時刻を求めずに済む条件)・[遮る面の交代](transport/shadow-expiry.md#遮る面が交代する瞬間に光は漏れるか)・[動く三頂点の平方完成](transport/shadow-expiry.md#遮蔽物の三頂点も動くときの平方完成)・[動く光源と受光点](transport/shadow-expiry.md#動く光源と受光点の組を一括判定する)・[速度で束を分ける](transport/shadow-expiry.md#速度のばらつきで束を分ける)・[動く線分の符号](transport/shadow-expiry.md#動く線分の符号を時間区間で確かめる)・[共有変位](transport/shadow-expiry.md#斜めの影で共有変位を消す)・[複数の束で探索を共有](transport/shadow-expiry.md#複数の束で輪郭の探索を共有する)・[輪郭BVHの接触下界](transport/shadow-expiry.md#輪郭のどこから接触を調べるか)・[面内の変形](transport/shadow-expiry.md#同じ平面で変形する遮蔽物の次数)・[内部辺と穴の縁](transport/shadow-expiry.md#三角形の継ぎ目を越えて影を保証する)・[三角形の影と光線束](transport/shadow-expiry.md#薄い三角形にも影の余裕はあるか)・[遮蔽物の再投影](transport/sampling.md#カメラが動いたら遮蔽物を再投影できるか)・[遮蔽物候補の画素間共有](transport/sampling.md#遮蔽物の候補を隣の画素に渡すには)・[遮蔽物の再利用](transport/sampling.md#前に影を落とした三角形で次の探索を省けるか)・[光路の生存判定](transport/sampling.md#光路の生存判定を対にすると何が減るか)・[画素内の対偶](transport/sampling.md#画素内の対偶サンプルはどこで効くか)・[符号付きフィルタ](transport/sampling.md#負の領域を持つフィルタでも鏡映は有利か)・[光源選択の逆評価](transport/sampling.md#光源を引いたときの確率を逆評価に使えるか)・[間接光の更新間隔](transport/sampling.md#市松模様で更新すれば各表面は必ず交互に更新されるか) |
| 光輸送 | [露光中の画像を毎回 CPU に戻す必要はあるか？](transport/linear-exposure.md)・[倍精度の合計を一度だけ戻す](transport/linear-exposure.md#倍精度で足すと転送はどれだけ減るか)・[静止背景と露光](transport/linear-exposure.md#静止背景は露光中に何回描くか)・[画素内の位置と露光時刻](transport/linear-exposure.md#画素内の4点に別々の時刻を割り当てると何が変わるか)・[平行移動する薄レンズ](transport/linear-exposure.md#平行移動する薄レンズの光線はどこまで使い回せるか)・[ピント送りと逆距離](transport/linear-exposure.md#ピント送りを距離の逆数で補間する理由)・[EXR 連番の中間ファイル](transport/linear-exposure.md#exr-連番で中間ファイルを省くと何が減るか)・[同期出力の待ち時間](transport/linear-exposure.md#同期出力で遅いフレームはどこで待ったか)・[HALF と転送量](transport/linear-exposure.md#exr-を-half-にすると転送も半分になるか) |
| 光輸送 | [水面の交点探索で飛沫の厚みも測れる？](transport/surface-mist.md)・[雪煙の内部照明](transport/surface-mist.md#雪煙の内部の明るさを全高度で求めるには)・[枝の影と方向求積](transport/surface-mist.md#斜めの光だけで真上の枝の影を追えるか)・[細い影と適合格子](transport/surface-mist.md#細い影は親セルの平均から見つかるか)・[適合格子の照明履歴](transport/surface-mist.md#格子を切り替えた瞬間の光の誤差をどう測るか)・[照明の読み戻しと転送量](transport/surface-mist.md#照明を読み戻さないと転送はゼロになるか)・[粒子と格子の転送量](transport/surface-mist.md#粒子と格子のどちらを送ると軽いか)・[粒子常駐と着地集計](transport/surface-mist.md#粒子を常駐させるといつ転送量が減るか)・[地表の常駐と収支](transport/surface-mist.md#地表も常駐させると何が残るか)・[融水の流束](transport/surface-mist.md#融水の流束を保存するか再計算するか)・[連鎖落雪の受け渡し](transport/surface-mist.md#連鎖落雪の受け渡しをいつ計上するか)・[曲がる枝の候補表](transport/surface-mist.md#曲がる枝の衝突候補を毎回作る必要はあるか)・[再破砕の質量配分](transport/surface-mist.md#再破砕で破片の数と質量をどう分けるか)・[着地と格子の丸め](transport/surface-mist.md#雪塊が着地する時刻と格子座標の丸め)・[雪の輪郭と質量](transport/surface-mist.md#雪の輪郭から破砕質量を読めるか)・[破片の検出限界](transport/surface-mist.md#見えた破片だけで推定誤差を評価してよいか)・[多方向からの楕円体復元](transport/surface-mist.md#複数方向の輪郭から楕円体を復元するには)・[空隙と質量](transport/surface-mist.md#閉じた空隙と輪郭からの質量推定)・[比体積で混合](transport/surface-mist.md#多孔質の塊を混ぜるときの比体積)・[水膜の縁と背景](transport/surface-mist.md#薄い水膜の縁だけ空の色になるのはなぜか) |
| 光輸送 | [煙の中で発光するとき、奥の光と同じ透過率を掛けてよいか？](transport/emitting-slab.md)・[濁りの上下と光源関数](transport/emitting-slab.md#濁りの上下を入れ替えると何が変わるか)・[手前と奥の照明の平均](transport/emitting-slab.md#手前と奥の照明を平均してよいか) |
| 光輸送 | [同じ気体量でも小さな気泡ほど水が白く見えるのはなぜ？](transport/bubble-size.md)・[色の濃さと濁り](transport/bubble-size.md#色の濃さと濁りを分けて調べるには)・[密集した泡の集約](transport/bubble-size.md#密集した泡をまとめると何粒の描画を省けるか)・[微細飛沫と光子の配分](transport/bubble-size.md#微細飛沫をまとめると集光模様まで変わるのはなぜか)・[泡膜の両面反射](transport/bubble-size.md#泡膜の外側も内側も空気なら反射は消えるか)・[干渉色と光線の共有](transport/bubble-size.md#薄膜の色を波長ごとに追うと光線も増えるか)・[液体に挟まれた膜](transport/bubble-size.md#液体に挟まれた膜で位相計算を省ける条件)・[合体後の面積誤差](transport/bubble-size.md#合体後の個数と体積を保てば散乱も保てるか) |
| 光輸送 | [煙のない区間を、輪郭を削らずに飛ばすには？](transport/ray-bounds.md)・[地表の霧と格子の高さ](transport/ray-bounds.md#地表の霧だけを薄い格子で運べるか) |
| 光輸送 | [一様な箱の媒質を、倍精度の光線参照でどこまで確かめられる？](transport/medium-reference-check.md) |
| 光輸送 | [空の透過と逆光は、1回の走査にまとめられる？](transport/backlight-fusion.md) |
| 光輸送 | [CPU の発生源を HLSL に移すと、どこで誤差が出る？](transport/source-port.md) |

### 画像処理

| 分野 | ノート |
|---|---|
| 画像処理 | [半精度の中間画像に小さな光を足すとどうなるか](image-processing/half-intermediate.md)・[融合後も中間丸めを残す条件](image-processing/half-intermediate.md#格納を省いて途中の丸めだけを残せるか) |
| 画像処理 | [8ビットのマスクを双線形補間するとき、丸めは何回必要か](image-processing/coverage-rounding.md) |
| 画像処理 | [黒点に合わせた画素がガンマ補正後に浮くのはなぜか](image-processing/levels-endpoints.md) |
| 画像処理 | [相関の山を補間しても、静止点が動くのはなぜか](image-processing/correlation-anchor.md)・[画像ピラミッドの転送範囲](image-processing/correlation-anchor.md#画像ピラミッドのどこまでを毎回送るか)・[追跡窓の勾配計算で補間を共有する](image-processing/correlation-anchor.md#追跡窓の勾配計算で補間を共有する)・[追跡点の補間をGPUに移すと転送は減るか](image-processing/correlation-anchor.md#追跡点の補間をGPUに移すと転送は減るか)・[デコードの先読みでどこまで待ち時間を隠せるか](image-processing/correlation-anchor.md#デコードの先読みでどこまで待ち時間を隠せるか)・[重なる動画窓で何枚のデコードを省けるか](image-processing/correlation-anchor.md#重なる動画窓で何枚のデコードを省けるか)・[短い先行推論で何が早まるか](image-processing/correlation-anchor.md#短い先行推論で何が早まるか)・[暫定表示の特徴を確定処理に渡せるか](image-processing/correlation-anchor.md#暫定表示の特徴を確定処理に渡せるか)・[共有の有無だけを比べるには](image-processing/correlation-anchor.md#共有の有無だけを比べるには)・[一括処理の幅を保ったまま重複を省くには](image-processing/correlation-anchor.md#一括処理の幅を保ったまま重複を省くには)・[小さく分割して丸めを合わせられるか](image-processing/correlation-anchor.md#小さく分割して丸めを合わせられるか)・[画像を分けてバッチ幅を変えるには](image-processing/correlation-anchor.md#画像を分けてバッチ幅を変えるには)・[分割時の余白をどこで作るか](image-processing/correlation-anchor.md#分割時の余白をどこで作るか)・[同じ分割でも連続領域をまとめると何が減るか](image-processing/correlation-anchor.md#同じ分割でも連続領域をまとめると何が減るか)・[実行方式を測って選ぶ費用をいつ回収できるか](image-processing/correlation-anchor.md#実行方式を測って選ぶ費用をいつ回収できるか)・[重なる窓の書き込み](image-processing/correlation-anchor.md#重なる窓の結合で何枚分の書き込みを省けるか)・[グラフの保持数](image-processing/correlation-anchor.md#形状ごとのグラフを何個残すか)・[複数フレームの平均類似度](image-processing/correlation-anchor.md#複数フレームの類似度を内積1回にまとめる)・[隣り合う画像対の転送量](image-processing/correlation-anchor.md#隣り合う画像対をまとめると転送はどれだけ減るか)・[2枚だけ残すときの同期](image-processing/correlation-anchor.md#2枚だけ残すときの同期)・[逐次探索の送信をまとめる](image-processing/correlation-anchor.md#逐次探索の送信をまとめる)・[追跡位置をいつ読み戻すか](image-processing/correlation-anchor.md#追跡位置をいつ読み戻すか) |
| 画像処理 | [切り抜きの面積が合っていても、なぜ合成で縁が目立つのか](image-processing/matte-metrics.md)・[二つの推定をどこで混ぜるか](image-processing/matte-metrics.md#二つの推定をどこで混ぜるか)・[マスクのしきい値と推論回数](image-processing/matte-metrics.md#マスクのしきい値を変えるたびに推論する必要はあるか)・[積分画像の参照数](image-processing/matte-metrics.md#局所平均を四隅から求めると何が減るか)・[マット収縮の比較回数](image-processing/matte-metrics.md#マットの収縮を横と縦に分けてもよいか)・[半透明部分と全体の誤差](image-processing/matte-metrics.md#半透明部分の誤差を下げても全体が悪化する理由)・[切り抜きの出力容量](image-processing/matte-metrics.md#切り抜きレイヤーを全画面で作る費用)・[輪郭の再推論とタイルの余白](image-processing/matte-metrics.md#輪郭の再推論とタイルの余白)・[背景減算後に緑の抑制は必要か](image-processing/matte-metrics.md#背景減算後に緑の抑制は必要か)・[背景だけでαの下限を求める](image-processing/matte-metrics.md#背景だけでαの下限を求める)・[背景の位置がずれたら下限をどうまとめるか](image-processing/matte-metrics.md#背景の位置がずれたら下限をどうまとめるか)・[位置合わせの標本を間引くと何が失われるか](image-processing/matte-metrics.md#位置合わせの標本を間引くと何が失われるか)・[半画素戻しても背景色が戻らない理由](image-processing/matte-metrics.md#半画素戻しても背景色が戻らない理由)・[背景候補を色の範囲にまとめると何を失うか](image-processing/matte-metrics.md#背景候補を色の範囲にまとめると何を失うか)・[縮小画像の候補を原寸で比較し直す理由](image-processing/matte-metrics.md#縮小画像の候補を原寸で比較し直す理由)・[色差の許容幅をαに換算するとき](image-processing/matte-metrics.md#色差の許容幅をαに換算するとき)・[毛先の色からαをどこまで戻せるか](image-processing/matte-metrics.md#毛先の色からαをどこまで戻せるか)・[ガラス越しの背景を同じ画素から引けるか](image-processing/matte-metrics.md#ガラス越しの背景を同じ画素から引けるか)・[背景の変位ごとに透過率も総当たりする必要はあるか](image-processing/matte-metrics.md#背景の変位ごとに透過率も総当たりする必要はあるか)・[反射を足す前に残差を平均する理由](image-processing/matte-metrics.md#反射を足す前に残差を平均する理由)・[細い光を残すには対向する二点を見る](image-processing/matte-metrics.md#細い光を残すには対向する二点を見る)・[斜め補間を市松配置で評価できるか](image-processing/matte-metrics.md#斜め補間を市松配置で評価できるか)・[反射が細いときに透過率をどう測るか](image-processing/matte-metrics.md#反射が細いときに透過率をどう測るか)・[透明素材のブロック合成で重み和を省ける条件](image-processing/matte-metrics.md#透明素材のブロック合成で重み和を省ける条件)・[屈折の境界を守る重みは何回計算するか](image-processing/matte-metrics.md#屈折の境界を守る重みは何回計算するか)・[変位が飛んだ場所は屈折境界か](image-processing/matte-metrics.md#変位が飛んだ場所は屈折境界か)・[曲がる境界を追うときに近くの票を重複させない方法](image-processing/matte-metrics.md#曲がる境界を追うときに近くの票を重複させない方法) |
| 画像処理 | [動画の修正後、どこまで再計算すればよいか](image-processing/temporal-recompute.md)・[形に沿うワイプ](image-processing/temporal-recompute.md#形に沿うワイプはどこまで使い回せるか)・[点描の累積誤差](image-processing/temporal-recompute.md#点描の個数が合っても縞が出る理由)・[混在画素の保存容量](image-processing/temporal-recompute.md#画素内の一部の標本だけ再利用するときの容量)・[履歴の打ち切りと時間差分の落とし穴](image-processing/temporal-recompute.md#履歴の打ち切りと時間差分の落とし穴)・[逆向きワープの更新範囲](image-processing/temporal-recompute.md#逆向きワープの更新範囲)・[再帰状態をどこに置くか](image-processing/temporal-recompute.md#再帰状態をどこに置くか)・[画像の型変換を転送のどちら側で行うか](image-processing/temporal-recompute.md#画像の型変換を転送のどちら側で行うか)・[内部解像度と状態容量](image-processing/temporal-recompute.md#内部解像度を半分にすると状態も四分の一になるか)・[マスクの差分容量](image-processing/temporal-recompute.md#マスクの差分は何バイトになるか)・[視差で開いた穴の動き](image-processing/temporal-recompute.md#視差で開いた穴の動きをどこで測るか)・[穴の履歴を読む座標](image-processing/temporal-recompute.md#穴の履歴をどの座標から読むか)・[補完色の一瞬の飛び](image-processing/temporal-recompute.md#補完色の一瞬の飛びを抑える)・[曲線の履歴は何個の数で足りるか](image-processing/temporal-recompute.md#曲線の履歴は何個の数で足りるか) |
| 画像処理 | [追加5本を近傍と履歴にどう分ける？](image-processing/history-budget.md) |
| 画像処理 | [GPU ベンチマークの誤差表示をどう確かめる？](image-processing/gpu-metric-reporting.md) |
| 画像処理 | [ウェーブレットの基底を選ぶ点数を、そのまま画質比較に使えるか](image-processing/wavelet-distortion.md) |
| 画像処理 | [透明レイヤーは先にまとめてよいか](image-processing/alpha-associativity.md)・[オーバーレイのα除算](image-processing/alpha-associativity.md#オーバーレイでもαの除算を省けるか)・[二色の小片と被覆率](image-processing/alpha-associativity.md#二色の間を動く小片にrgbaは必要か) |
| 画像処理 | [ガウスぼかしを横と縦に分けると何が減るか](image-processing/separable-gaussian.md)・[縦ぼかしと履歴の融合](image-processing/separable-gaussian.md#縦ぼかしの出力をそのまま履歴に混ぜられるか)・[低解像度のくもり](image-processing/separable-gaussian.md#レンズのくもりを低解像度でぼかすと何が減るか) |
| 画像処理 | [実画像の空間デノイズで学習はガウシアンに勝つか](image-processing/neural-denoise.md)・[OIDNの実行先と初期化費](image-processing/neural-denoise.md#デノイザーの実行先と初期化費)・[平均とGPU共有](image-processing/neural-denoise.md#平均してから共有すると何を節約できるか)・[分離フィルタの共有と実測](image-processing/neural-denoise.md#分離フィルタの共有と実測)・[対数変換の共有](image-processing/neural-denoise.md#対数変換を先に済ませると速いか)・[混合材質の反射分離](image-processing/neural-denoise.md#混合材質の反射をどの方向で分けるか)・[推論時の特徴画像の省略](image-processing/neural-denoise.md#学習用の特徴画像を推論でも保存する必要があるか)・[デノイズと撮影モデルの切り分け](image-processing/neural-denoise.md#デノイズと撮影モデルの改善をどう分けるか)・[蝋と金縁の局所誤差](image-processing/neural-denoise.md#表示差が小さくても蝋の中の光は収束したか)・[色差の重みと輪郭](image-processing/neural-denoise.md#色差の重みをラプラス型にすると常に輪郭を守れるか)・[近傍の共有と読み出し](image-processing/neural-denoise.md#近傍を共有すると読み出し回数はどう変わるか)・[縦横の順序と平均](image-processing/neural-denoise.md#横と縦の処理順を両方試して平均すると得か)・[片軸の平滑化](image-processing/neural-denoise.md#片方の軸だけで平滑化してよいか)・[軸の自動選択](image-processing/neural-denoise.md#平滑化する軸を画素ごとに選べるか) |
| 画像処理 | [フィルタ後のノイズ量を少ない作用回数で調べるには](image-processing/filter-trace.md) |
| 画像処理 | [矩形の画素和を 4 点で求めるには・固定幅の移動和との使い分け](image-processing/integral-image.md) |

### 物理計算

[圧力投影と粒子往復後の発散・APICの勾配補正・二次Bスプライン・ガラーキン粗格子と降伏の接線・Newton方向の再利用](physics/parcel-divergence.md)・[降伏流体の深さ積分と盛り上がりの検証](physics/yield-leveling.md)・[攪拌と静置による構造回復](physics/yield-leveling.md#同じ傾きで注いでも直前の攪拌が効くか)・[降伏による停止と円管流の検算](physics/yield-leveling.md#低速で発散する見かけ粘度を経由せずに止める)・[せん断増粘と膨張圧](physics/yield-leveling.md#せん断増粘と膨張圧をどう切り分けるか)・[動的ジャミングの前線](physics/yield-leveling.md#固まる前線と衝撃物の移動は同じか)・[反発と間隙圧の切り分け](physics/yield-leveling.md#球が跳ねたら接触網が弾性を持ったのか)

| 分野 | ノート |
|---|---|
| 物理計算 | [反る物体の伝熱と投影面積](physics/projected-contact.md)・[上面の折り返しの検査](physics/projected-contact.md#閉じた立体でも上面だけが折り返すか)・[束の方向と近接](physics/projected-contact.md#束が揃うことと密になることをどう分けるか)・[折り返しと自己接触](physics/projected-contact.md#折り返した一本のどこまでを隣とみなすか)・[鎖の長さと三重対角行列](physics/projected-contact.md#鎖の長さを戻すとき密行列は必要か)・[線分の端点による接触除外](physics/projected-contact.md#線分の端点だけで接触を除外できるか)・[接触反復の再利用](physics/projected-contact.md#接触反復で使い回せる量)・[回転の座標系](physics/projected-contact.md#角運動量が保存されても姿勢が間違う場合)・[角運動量とエネルギー](physics/projected-contact.md#角運動量が合ってもエネルギーは減るか)・[総括熱抵抗の二重計上と表面分割](physics/projected-contact.md#実測した熱伝達率をどこに入れるか) |
| 物理計算 | [閉じた膜の体積が合っても、中身が詰まっているとは限らない](physics/closed-surface-moments.md)・[水中体積と切断面](physics/closed-surface-moments.md#水面で切った物体の体積にはふたが必要か) |
| 物理計算 | [傾けても薄層が平行移動するのはなぜか](physics/thin-layer-drag.md) |
| 物理計算 | [水彩のにじみが止まったとき、顔料はどこへ行ったか](physics/watercolor-transport.md)・[曲がる薄片の吸水位置](physics/watercolor-transport.md#曲がる薄片で濡れの境界をどこに置くか) |
| 物理計算 | [湿った砂で近似するのは水量か、流れやすさか](physics/wet-matter.md) |
| 物理計算 | [レンズ上の水滴が合流すると半径は何倍になるか](physics/lens-droplet-merge.md) |
| 物理計算 | [写真のシルエットで3Dメッシュを切り出せば形状を復元できるか](physics/mesh-view-mask.md) |
| 物理計算 | [路面の欠損を水深ゼロとしてよいか](physics/unknown-ground-mask.md) |
| 物理計算 | [固定間隔の標本だけで障害物の通過を検出できるか](physics/voxel-segment.md) |
| 物理計算 | [Ozaki II の整数積は何個の法で復元できるか](physics/ozaki-reconstruction.md) |
| 物理計算 | [低精度の解を高精度残差で改良できるか](physics/mixed-precision-refinement.md) |
| 物理計算 | [小さな値の累積を補償すると何が変わるか](physics/summation-precision.md) |
| 物理計算 | [小さな低ランク更新で線形系を解き直すには](physics/woodbury-update.md) |
| 物理計算 | [噴水の水柱は、頂点に近づくと細くなる？](physics/jet-area.md) |
| 物理計算 | [ばねが勝手に激しく揺れ始めるのはなぜ？](physics/integration.md) |
| 物理計算 | [流体の圧力を解くとき、なぜ最初の近傍参照を省ける？](physics/pressure.md)・[障害物が動いても圧力行列を使い回せるか](physics/pressure.md#障害物が動いても圧力行列を使い回せるか)・[圧力初期値の学習と損益分岐](physics/pressure.md#圧力の初期値を学習すると何反復で元が取れるか)・[波先の局所圧力計算](physics/pressure.md#波先だけを立体化すると圧力計算はどこまで減るか) |
| 物理計算 | [粗い格子へ移す残差は全点で必要か？](physics/multigrid-transfer.md) |
| 物理計算 | [渦の中心で発散せずに回転方向を反転するには？](physics/fire-whirl.md) |
| 物理計算 | [渦度補強による誤差の増幅を抑えるには？](physics/curl-gradient.md) |
| 物理計算 | [Curl Noise の速度場で、粒子を何 Hz で進めればよいか？](physics/curl-noise.md)・[壁に沿って膜を流すときに厚さが増えるのはなぜか](physics/curl-noise.md#壁に沿って膜を流すときに厚さが増えるのはなぜか) |
| 物理計算 | [竜巻のどこで凝結ノイズを省けるか？](physics/vortex-bounds.md) |
| 物理計算 | [粒子の座標を半分の容量にすると、どれくらい位置がずれる？](physics/particle-storage.md)・[画面タイルの再計算](physics/particle-storage.md#画面タイルの範囲を粒子ごとに残すと得か) |
| 物理計算 | [着地した火の粉の残熱で地面の燃料は燃える？](physics/ember-ground-heat.md) |
| 物理計算 | [円環状の発生源を外接矩形で走査する必要はある？](physics/source-annulus.md) |
| 物理計算 | [再開ファイルの設定キーに何を含める？](physics/restart-key.md) |
| 物理計算 | [凝結の潜熱で積乱雲の塔と傘はどこまで伸びる？](physics/convective-cloud.md) |
| 物理計算 | [竜巻の風向を高さで回すと、与えた角度のどこまでが残る？](physics/tornado-veer.md) |
| 物理計算 | [飛散物が地面や障害物に当たったとき何を残す？](physics/debris-interaction.md) |
| 物理計算 | [竜巻の渦を他の現象に重ねると何が変わる？](physics/generic-vortex.md) |
| 物理計算 | [流体中の障害物を流れに追従させるとき、何を読む？](physics/moving-obstacle.md) |
| 物理計算 | [火の粉が気流へ運動量を返すと何が保存される？](physics/particle-momentum.md) |
| 物理計算 | [入れ替える2つの格子で、境界の状態はどちらが持つ？](physics/swap-boundary.md) |
| 物理計算 | [煙の格子状の筋は、転送の対称性でどこまで減らせる？](physics/smoke-sharpen-symmetry.md) |
| 物理計算 | [高周波の速度ディテールを足すと煙の細部は増える？](physics/wavelet-turbulence.md) |
| 物理計算 | [流体の計算と観測をどう分ける？](physics/shared-field.md) |
| 物理計算 | [風が最も強い瞬間に、物体も最も大きく曲がる？](physics/wind-response.md) |
| 物理計算 | [加速する水槽で、壁を動かさずに液面を揺らせる？](physics/accelerating-tank.md) |
| 物理計算 | [水面が水平なのに、川底の段差から波が出るのはなぜ？](physics/lake-at-rest.md) |
| 物理計算 | [水面の流れだけから、奥で逆向きに流れる様子を作れる？](physics/return-flow.md) |
| 物理計算 | [飛沫が戻るまで海面の平均高さはどう変わる？](physics/spray-volume.md) |
| 物理計算 | [着水するたびに波紋を解き直す必要はある？](physics/ripple-response.md) |
| 物理計算 | [正方格子の波紋はなぜ四角くなる？](physics/wave-grid.md) |
| 物理計算 | [シャンプーの跳ね返りを描くとき、どの液量を数える？](physics/kaye.md)・[糸の切れ目](physics/kaye.md#細い糸のつながりはいつ消す)・[輪郭と転送量](physics/kaye.md#拡大しても糸の縁を保つには)・[露光](physics/kaye.md#動く糸の露光をどこで平均する) |
| 物理計算 | [圧力補正で水のあるセルを毎回探す必要はある？](physics/pressure-list.md) |
| 物理計算 | [流入を絞った後、全セルの水量を計算し直す必要はある？](physics/receiver-limit.md) |
| 物理計算 | [粒子の発生源を選ぶとき、全セルの確率配列は必要？](physics/emitter-sampling.md) |
| 物理計算 | [流速が一定でも時間刻みの再試行が続くのはなぜ？](physics/courant-step.md) |
| 物理計算 | [水面を探す光線はどこまで空間を飛ばせる？](physics/empty-bricks.md)・[座標を曲げる場合](physics/empty-bricks.md#座標を曲げる場合) |
| 物理計算 | [雨粒の平均速度と観測面](physics/rain-flux.md)・[粒子が減っていないのに水が減って見えるのはなぜか](physics/particle-volume.md)・[保存した時刻を減らすと物理計算も減るか](physics/particle-volume.md#保存した時刻を減らすと物理計算も減るか)・[蒸発量と面積](physics/particle-volume.md#蒸発量を気泡に渡すときの面積)・[粒子と水膜の更新周期](physics/particle-volume.md#異なる更新周期で粒子を水膜に渡すとき水はどこにあるか)・[流路の円弧と面積](physics/particle-volume.md#流路の断面を粗く描いても水量を合わせられるか)・[泡膜の面積と露光](physics/particle-volume.md#消える泡の面積に合わせて露光の標本時刻を選べるか)・[泡膜が消える時間](physics/particle-volume.md#泡膜の収縮を毎コマ描けば見えるか)・[泡の境界で消えた水](physics/particle-volume.md#流路が消えたら排液と数えてよいか)・[共有膜の曲げと体積補正](physics/particle-volume.md#共有膜を曲げると各泡の体積はどう変わるか)・[共有膜と泡の体積](physics/particle-volume.md#共有膜を作ると泡の体積が減ったように見えるのはなぜか)・[格子から泡への受け渡し](physics/particle-volume.md#格子から泡を取り出すとき一個未満の量をどうするか)・[端のセルと密度の平滑化](physics/particle-volume.md#描画用に密度をならすとき端のセルはどうする) |
| 物理計算 | [同じ波を複数の視点から撮るとき、何回解けばよい？](physics/multiple-views.md) |
| 物理計算 | [巻き波の断面に穴があれば、空気は閉じ込められているか](physics/breaker-cavity.md) |
| 物理計算 | [遠景の波を局所的な砕波に伝えるには、海全体の履歴が要る？](physics/ocean-strip.md) |
| 物理計算 | [波長で海面を分けると、どの逆FFTを省ける？](physics/ocean-bands.md) |
| 物理計算 | [砂粒の8分割と細かい計算の比較](physics/particle-volume.md#砂粒を8個に分けたら高解像度の計算と比べられるか)・[90度回転の検査](physics/particle-volume.md#正方形の砂柱で90度回転をどう検査するか)・[質量分布から位置への勾配](physics/particle-volume.md#粒子の位置を動かす勾配を質量分布からどう得るか)・[環状の砂山の穴](physics/particle-volume.md#環状の砂山で外周の一致だけを見てよいか)・[格子質量の時間差](physics/particle-volume.md#格子質量の時間差を一枚の作業格子で求めるには)・[粒子履歴の転送量](physics/particle-volume.md#粒子の履歴をgpuに残すと何バイト省けるか)・[ソルバーからの直接参照](physics/particle-volume.md#ソルバーの配列から直接読むと何が残るか)・[粒子描画と読み戻し](physics/particle-volume.md#粒子の座標と画像のどちらを読み戻すか)・[小球と等値面の和集合](physics/particle-volume.md#等値面と小粒の体積を二重に数えないには)・[弾性体積と空隙](physics/particle-volume.md#砂の変形勾配はどの体積を表すか)・[局所体積の感度](physics/particle-volume.md#局所しきい値の効きを一度の走査で測るには)・[ずらした区画の同時計数](physics/particle-volume.md#ずらした区画で体積を数え直す必要はあるか)・[占有表の再利用](physics/particle-volume.md#反復中に小球の占有表を作り直す必要はあるか)・[感度と省略条件](physics/particle-volume.md#感度がゼロなら局所補正を省いてよいか)・[密度上限の再利用](physics/particle-volume.md#密度の上限を次の反復でも使えるか)・[上限表と境界頂点](physics/particle-volume.md#密度生成と上限表の構築をまとめるときの境界)・[しきい値の同点処理](physics/particle-volume.md#体積が同じならどのしきい値を返してもよいか)・[ヒストグラムの競合](physics/particle-volume.md#ヒストグラムの競合をどこでまとめるか)・[空区画の再判定](physics/particle-volume.md#空の区画を補正後も飛ばせるか)・[区画の共有](physics/particle-volume.md#一つの区画リストで平滑化と補正を兼ねるには)・[光線と高さ上限](physics/particle-volume.md#高さ上限でまとめて何点飛ばせるか)・[微粒子の選別と描画](physics/particle-volume.md#微粒子の選別を画面の標本間で共有できるか)・[可変長と遮蔽](physics/particle-volume.md#遮蔽で減った件数はそのままメモリ削減になるか)・[深度と登録の融合](physics/particle-volume.md#深度を調べた時点で登録を終えられるか)・[深度の丸めと受け渡し](physics/particle-volume.md#深度バッファに移すと粒の色が変わるのはなぜか)・[共有資源とフェンス](physics/particle-volume.md#共有テクスチャで省けるコピーと残る待ちは何か)・[陰影の入力費](physics/particle-volume.md#陰影を移すと新たに何を運ぶか)・[前後の区画と初期化](physics/particle-volume.md#前のフレームの密度をどこまで消すか)・[初期化と散布の同期](physics/particle-volume.md#初期化と粒子散布を一つにすると何が残るか)・[表面粒子と三角形数](physics/particle-volume.md#砂の内部の粒まで三角形にする必要はあるか) |
| 物理計算 | [体積率の輸送で、なぜ水面がにじむ？](physics/vof-transport.md)・[圧力残差と面開口率](physics/vof-transport.md#圧力投影の誤差はどの面積で測るか)・[円筒壁と気泡の判定](physics/vof-transport.md#円筒壁の切断セルで気泡を数える前に)・[破砕と連結成分](physics/bond-connectivity.md)・[平衡探索中の履歴配列](physics/bond-connectivity.md#平衡を探すたびに全接点の次履歴を保存するか)・[気泡を囲む補強材の破断温度](physics/bond-connectivity.md#補強材が切れる時刻だけなら毎回力の釣り合いを解く必要があるか)・[再接触の近傍探索](physics/bond-connectivity.md#再接触で近傍リストを使い回す条件)・[破砕の収束試験](physics/bond-connectivity.md#一撃の誤差と連鎖の誤差を分ける)・[破断時刻の探索](physics/bond-connectivity.md#破断時刻の探索で履歴を二重に進めない)・[破片の分布と粒の行き先](physics/bond-connectivity.md#破片の分布と粒の行き先)・[連鎖の分布の再集計](physics/bond-connectivity.md#連鎖の相関を残して分布を再集計する)・[円形結合の断面積分](physics/bond-connectivity.md#曲がった円形の結合を何点で調べるか)・[損傷履歴の保存量](physics/bond-connectivity.md#損傷の履歴は何個の値で足りるか)・[損傷と滑りの仕事](physics/bond-connectivity.md#損傷と滑りが同時に進むときの仕事)・[亀裂の成長時間](physics/bond-connectivity.md#定常試験から亀裂の成長時間は決まるか)・[進展条件の上限](physics/bond-connectivity.md#亀裂の進展条件に届かない場合を先に判定する)・[隣接結合の和](physics/bond-connectivity.md#結合どうしの隣接表を作らずに周囲の和を求める)・[亀裂先端の局所解](physics/bond-connectivity.md#亀裂先端だけを解くと強く見える理由)・[衝突後の観測時間](physics/bond-connectivity.md#衝突破砕の比較は何秒後に行うか)・[変位予測の教師データ](physics/bond-connectivity.md#変位予測の教師データを小さくできるか)・[破断予測と求解数](physics/bond-connectivity.md#次の破断を予測すると物理計算は減るか)・[省略候補の誤差](physics/bond-connectivity.md#自信のある端点だけなら誤差は小さいか)・[予測段と力の評価回数](physics/bond-connectivity.md#予測段を省いたのに力の評価回数が増える理由)・[領域境界の接触計算](physics/bond-connectivity.md#粒子を半分に絞ると接触計算も半分になるか)・[ばね網の初期剛性](physics/bond-connectivity.md#等方なばね網の初期剛性を方向平均する)・[局所細分化と偽の気泡](physics/vof-transport.md#水量を保って細分化しても気泡が増えるのはなぜか)・[体積率の保存と可逆圧縮](physics/vof-transport.md#体積率を保存するときに何を圧縮するか)・[超解像で親の水量を保つ](physics/vof-transport.md#超解像で子セルの水量を親に合わせるには)・[水量補正と復元誤差](physics/vof-transport.md#水量の補正だけで復元誤差は変わるか)・[水面移動と誤差の集計範囲](physics/vof-transport.md#水面を含むセルだけで時間差を測るときの落とし穴)・[時間差損失の推論数](physics/vof-transport.md#時間差の損失に両方の時刻の推論が必要か)・[水量保存と復元誤差の下限](physics/vof-transport.md#粗い計算の水量を保存すると復元誤差はどこまで下がるか)・[親セル間の再配分](physics/vof-transport.md#親セルの間で水を移すと誤差の下限は変わるか)・[水膜のつながり](physics/vof-transport.md#断面水量が滑らかなら水膜もつながるか)・[流れる穴の検査](physics/vof-transport.md#流れる穴を埋めすぎていないか)・[再配分の初期値と勾配](physics/vof-transport.md#水を動かさない初期値から学習できるか)・[壁と子セルの容量](physics/vof-transport.md#壁を細かくしたら親の水を収容できるか)・[面の選択と推論量](physics/vof-transport.md#補正する面を間引くとどれだけ計算が減るか)・[局所誤差と流量の寄与](physics/vof-transport.md#改善したセルだけで流量を計算してもよいか)・[離れた提案の同時評価](physics/vof-transport.md#離れた流量の効果をまとめて測れるか)・[親と子で逆転する誤差](physics/vof-transport.md#親の誤差が下がれば子の誤差も下がるか)・[水量制約の微分](physics/vof-transport.md#水量を合わせる二分探索にどう勾配を通すか)・[気液の交換対称性](physics/vof-transport.md#気液を入れ替えても同じ重みになるか)・[Haarの詳細係数と水量](physics/vof-transport.md#水量を固定したとき八つの出力は必要か)・[三方向と混合成分](physics/vof-transport.md#三方向の詳細だけで復元できない模様は何か)・[係数の省略と融合](physics/vof-transport.md#混合係数を省いた効果と演算融合の効果を分けるには)・[子の容量制約と転送量](physics/vof-transport.md#子の容量制約をGPUへ移すと転送量も減るか)・[水量の直接描画](physics/vof-transport.md#復元した水量を画像にして戻すと何バイトになるか)・[補間と空区間](physics/vof-transport.md#空区間の省略と半精度化の差をどう分けるか)・[混合精度と水面](physics/vof-transport.md#親の平均だけで水面付近を選べるか)・[近傍の特徴共有](physics/vof-transport.md#水面を再計算するとき隣の特徴を何回使えるか)・[占有判定の融合](physics/vof-transport.md#占有判定はどの時点でまとめられるか)・[履歴とグラフの記録費](physics/vof-transport.md#履歴付きの描画を何回再生すると記録費を回収できるか)・[解析解と区間検査](physics/vof-transport.md#界面の解析解で二分法の丸めを保つには)・[近傍のビット展開](physics/vof-transport.md#近傍の印を何ビットずつ広げるか)・[空区画の抽出費](physics/vof-transport.md#空の語を除けば近傍の展開は速くなるか)・[掃引量と圧力](physics/vof-transport.md#圧力を決める前にどの流量を測るか)・[再計算する面とセル](physics/vof-transport.md#再計算するセルと面をどう分けるか) |
| 物理計算 | [引き波で岩場の水が一枚の板に見えるのはなぜ？](physics/backwash.md)・[開いた滝の水量をどう検算するか](physics/backwash.md#開いた滝の水量をどう検算するか)・[格子の接続](physics/backwash.md#二つの格子から一枚の水面を作るには)・[細分化と水量](physics/backwash.md#細分化した水の量を角で切り捨てずに保つには)・[平滑化した水面から水量を読み取れるか](physics/backwash.md#平滑化した水面から水量を読み取れるか)・[細い水筋の保護](physics/backwash.md#細い水筋を削る方向だけ平滑化を弱められるか)・[水筋と塊の判定](physics/backwash.md#水筋と小さな塊をどう見分けるか)・[塊を残す丸め方](physics/backwash.md#小さな塊を残したまま輪郭を丸めるには)・[分裂を数える](physics/backwash.md#落下中の分裂を何回見たと数えるか)・[合流の飛沫](physics/backwash.md#格子で合流の飛沫をどこに出すか)・[着水と面質量](physics/backwash.md#飛沫の着水で面の質量も変わるとき)・[破断時の速度](physics/backwash.md#水膜の破断でセルを空にするときに速度が跳ねる理由) |
| 物理計算 | [流速がゼロの衝突点で、なぜ白波が立つ？](physics/foam-collision.md) |
| 物理計算 | [グラスに残る気泡はいつ動き始めるか](physics/bubble-pinning.md)・[壁際の液面の計算範囲](physics/bubble-pinning.md#壁際の液面をどこまで計算するか)・[球冠の角度を直接戻す](physics/bubble-pinning.md#球冠の体積から接触角を直接戻す)・[角度分布と保持力](physics/bubble-pinning.md#接触線の角度分布で保持力は変わるか)・[成長と接触幅](physics/bubble-pinning.md#成長する泡の接触幅は一定か) |
| 物理計算 | [白波の跡を長く残すには、過去の海面を全部保存する必要がある？](physics/foam-history.md)・[合体と泡の共有膜](physics/foam-history.md#合体した泡の膜をどう描くか)・[泡を作る仕事と白さ](physics/foam-history.md#砕波のエネルギーを固定しても小さい泡ほど白いか)・[水中の気泡量と光散乱](physics/foam-history.md#水中の気泡量から散乱を計算するには)・[泡の被覆率と寿命](physics/foam-history.md#水面の泡は粒数と面積のどちらで比べるか)・[一様分布と移流の比較](physics/foam-history.md#一様な泡と流れで運ぶ泡は何を揃えて比べるか) |
| 物理計算 | [流体の壁で、隣のセルをゼロにしても水が通るのはなぜ？](physics/wall-potential.md) |
| 物理計算 | [障害物がある流路で分布を1組に減らせるか](physics/duct-aa.md) |
| 物理計算 | [格子に合わない障害物は、どう扱う？](physics/immersed-boundary.md)・[動く壁の反作用](physics/immersed-boundary.md#動く壁に圧力の反作用を返す)・[力積の集計と丸め](physics/immersed-boundary.md#力積を反復の最後にまとめてよい条件) |
| 物理計算 | [波に乗るカメラはどの範囲の傾きを拾うか](physics/deck-plane.md) |
| 物理計算 | [海底の近くで、水粒子の軌道が平たくなるのはなぜ？](physics/wave-orbits.md) |
| 物理計算 | [砂山の表面だけが滑るのはなぜ？](physics/granular-friction.md)・[引き波と浮遊砂](physics/granular-friction.md#引き波で濁りが消えた砂はどこへ行くか)・[二層での沈降](physics/granular-friction.md#砂の濁りは二層に分けると増えるか)・[足跡と地下水](physics/granular-friction.md#足跡の深さだけで水たまりを決められるか)・[引き波と砂量の収支](physics/granular-friction.md#波が引いた後に足跡は埋まったか)・[粒子削減と砂面の超解像](physics/granular-friction.md#粗い粒子計算は細かい砂面の縮小と同じか) |
| 物理計算 | [融けた部分だけを抜くと残りの温度は変わるか](physics/phase-outflow.md)・[酸素が足りない刻みで燃焼熱をどう計上するか](physics/reaction-budget.md) |
| 物理計算 | [雪の塊は、なぜ崩れても形を残す？](physics/snow-mpm.md)・[空中の粉の着地時刻](physics/snow-mpm.md#空中の粉の着地時刻をどこまで細かく探すか)・[終端沈降での積分省略](physics/snow-mpm.md#終端沈降で残りの積分を省けるか)・[枝への着雪判定](physics/snow-mpm.md#揺れる枝への着雪判定をどこまで省けるか)・[枝のたわみと落雪](physics/snow-mpm.md#雪を載せた枝のたわみから何が分かるか)・[静的変位と振動](physics/snow-mpm.md#静的なたわみが合えば揺れの速さも合うか)・[幹と枝の連成](physics/snow-mpm.md#幹と枝を連成すると全組み合わせの行列が要るか)・[枝のねじれ角と剛性](physics/snow-mpm.md#枝先のねじれ角から剛性をどう決めるか)・[先端の線密度](physics/snow-mpm.md#枝先の質量は径の何乗で減るか)・[雪煙と粒径](physics/snow-mpm.md#雪煙の白さを同じ質量で比較する)・[視程と時間平均](physics/snow-mpm.md#雪煙の視程はどの量を先に平均するか)・[上流の雪と領域収支](physics/snow-mpm.md#上流の雪を渡したとき全体の収支は閉じるか)・[終端速度と空気への反作用](physics/snow-mpm.md#終端速度の雪粒は空気を押すか)・[雪の破片の代表粒子](physics/snow-mpm.md#砕けた雪粒を何個追跡するか)・[基準風の共有](physics/snow-mpm.md#飛雪の基準風は粒子ごとに引く必要があるか)・[乱流拡散の勾配](physics/snow-mpm.md#高さで変わる乱流拡散と粒子の偏り)・[合成渦と局所強度](physics/snow-mpm.md#合成した渦の強さを場所ごとに変えてよいか)・[斜面の剥離と逆流](physics/snow-mpm.md#斜面で上昇流が見えたら風は剥離したのか)・[枝葉の平均速度と抗力](physics/snow-mpm.md#動く枝葉の風速を平均してよいか)・[雪塊の分裂と運動量](physics/snow-mpm.md#雪塊を二つに割るとき速度をどう配るか)・[粉雪の初回到達](physics/snow-mpm.md#粉雪が一度でも届いた高さを数える)・[衝突で空気を押す仕事](physics/snow-mpm.md#衝突で空気を押すとき既存の風を無視できるか)・[新雪と古い雪の硬さ](physics/snow-mpm.md#新雪で覆われたら古い雪の硬さは消えるか)・[融解潜熱と層間の熱収支](physics/snow-mpm.md#雪が融けている間の熱はどこへ行くか)・[木陰の融水と内部の氷](physics/snow-mpm.md#木陰の融水はどの層で凍るか)・[融水の横流れ](physics/snow-mpm.md#雪の下を横に流れる水を二重に数えない)・[粉雪交換の転送量](physics/snow-mpm.md#粉雪の交換で何を転送するか)・[三節点と疎格子の再利用](physics/snow-mpm.md#三節点の参照先はいつ変わるか)・[放出と着地の運動量](physics/snow-mpm.md#粉雪が床に戻るとき何を足すか)・[粉雪の軌道と八分割](physics/snow-mpm.md#粉雪を八つに分けるとき何と比較するか)・[表面の超解像と基準面](physics/snow-mpm.md#表面の超解像で何を節約できるか)・[踏み込み深さと硬化の上限](physics/snow-mpm.md#同じ深さまで踏むと雪質の違いは見えるか) |
| 物理計算 | [GPU に移植した計算が CPU と一致しないとき、何を疑う？](physics/gpu-parity.md)・[独立計算の並行実行](physics/gpu-parity.md#独立した計算を別キューに出すと何秒縮むか)・[一時画像の領域共有](physics/gpu-parity.md#一時画像はいつ同じ領域を使えるか)・[タイムスタンプの集約](physics/gpu-parity.md#gpuタイムスタンプをまとめると何が隠れるか)・[上下反転の位置](physics/gpu-parity.md#上下反転はどこで一度だけ行うか)・[学習初期値の半精度化](physics/gpu-parity.md#学習初期値を半精度にすると何が増えるか)・[融合と交互計測](physics/gpu-parity.md#gpu-の融合で削れる中間配列と時間の測り方)・[右辺の一括処理](physics/gpu-parity.md#まとめて解ける右辺はどれか)・[初期値と前処理](physics/gpu-parity.md#初期値と前処理で推論の損益はどう変わるか)・[残差予測の損益分岐](physics/gpu-parity.md#残差予測で補正反復を何回省けるか)・[連成とGPU往復](physics/gpu-parity.md#連成で何回の往復を省けるか)・[気体の熱と圧縮仕事](physics/gpu-parity.md#空洞の温度と圧力を毎回二変数で反復する必要はあるか)・[局所時間刻みと流束](physics/gpu-parity.md#局所時間刻みで省ける面はどこか)・[粗密境界と面数順](physics/gpu-parity.md#セルが減ったのに面流束の計算が遅い理由)・[空洞の圧力荷重](physics/gpu-parity.md#空洞の圧力を節点に戻すとき全自由度を摂動する必要があるか)・[界面履歴の独立性](physics/gpu-parity.md#界面履歴を何列持てばよいか)・[連成の残差と緩和](physics/gpu-parity.md#連成の反復を減らすときの残差の単位)・[適応刻みで試行数が増える条件](physics/gpu-parity.md#適応刻みで採用回数が減っても遅くなる理由)・[格子の面流束を4色で処理できる条件](physics/gpu-parity.md#格子の面流束を4色で処理できる条件)・[散布の再現性と転送の節約](physics/gpu-parity.md#散布の再現性と転送の節約は別々に測る) |
| 物理計算 | [板の応力波は、どこまで損傷として残す？](physics/fracture-wave.md) |
| 物理計算 | [多重格子の演算をまとめると、なぜ遅くなることがあるか](physics/multigrid-fusion.md) ・ [構造上のゼロと差分更新](physics/multigrid-fusion.md#係数がゼロになったら格納場所も消すか) ・ [水面の予約セル](physics/multigrid-fusion.md#水面が戻るなら席を残せるか) ・ [低次元初期値](physics/multigrid-fusion.md#学習した基底とニューラル推論を分ける) ・ [移動する領域の履歴](physics/multigrid-fusion.md#動く水面の履歴をどの番号で持つか) ・ [増分SVD](physics/multigrid-fusion.md#移動窓の更新で省けるのはどの計算か) ・ [空行と境界の誤差](physics/multigrid-fusion.md#空行を省くと残差だけでは検出できない誤りがある) ・ [履歴圧縮と解の誤差](physics/multigrid-fusion.md#履歴の圧縮誤差と解の誤差は同じか) ・ [履歴を残さない更新](physics/multigrid-fusion.md#履歴そのものを捨てると何が変わるか) ・ [補間の枝刈り](physics/multigrid-fusion.md#補間を削ると何が減るか) ・ [Newton法の内側の精度](physics/multigrid-fusion.md#newton法の内側をどこまで解くか) |
| 物理計算 | [破片の体数を減らすと、破砕はどれだけ速くなる？](physics/fragment-lod.md)・[再構築の判定間隔](physics/fragment-lod.md#木の再構築をいつ決めるか)・[除荷と破断仕事](physics/fragment-lod.md#除荷した弾性エネルギーをもう一度数えていないか)・[多点衝突の仕事](physics/fragment-lod.md#多点衝突の仕事をどう配るか)・[破断の刻み幅](physics/fragment-lod.md#同じ破片数なら刻み幅は十分か)・[衝突速度と再利用](physics/fragment-lod.md#衝突速度だけ変わるとき応力波を再計算するか)・[曲面破片](physics/fragment-lod.md#曲面破片の体積と割れ方をどう分けて調べるか)・[結合長と破断](physics/fragment-lod.md#格子を細かくすると割れなくなるのはなぜか)・[亀裂の接続と破片](physics/fragment-lod.md#縁まで割れたら必ず二つに分かれるか)・[木の再利用](physics/fragment-lod.md#木を組み直さずに粒子を追えるか)・[常駐と探索](physics/fragment-lod.md#常駐と探索の節約を分ける)・[外接箱の効果](physics/fragment-lod.md#外接箱で何を省けるか)・[回転中の分割](physics/fragment-lod.md#回転中に割れたら速度はどう渡すか)・[亀裂面の比較](physics/fragment-lod.md#面積が一致したら亀裂も同じか)・[破断面と供給域](physics/fragment-lod.md#亀裂が増えるたびに全供給経路を調べ直す必要はあるか)・[迂回路の更新](physics/fragment-lod.md#亀裂を迂回する距離はどこまで更新するか)・[剛体化で消える振動](physics/fragment-lod.md#弾性片を剛体にするとどのエネルギーが消えるか)・[振動の折り返しと切り替え](physics/fragment-lod.md#振動の折り返しで剛体化してよいか)・[衝突後の弾性復帰](physics/fragment-lod.md#衝突後の復帰でエネルギーが増える理由)・[破砕の速度補間](physics/fragment-lod.md#破砕プレビューは速度補間で足りるか)・[自由片と固定枠](physics/fragment-lod.md#自由片を数えるときに固定枠を除く理由)・[格子の向きと角度の集計](physics/fragment-lod.md#格子の向きは四次だけで測れるか)・[破断長の方向依存](physics/fragment-lod.md#破断長を格子で数えると四角くなるのはなぜか)・[再衝突と残留ひずみ](physics/fragment-lod.md#再衝突が原因で増えた破片をどう数えるか)・[破断候補の並列除外](physics/fragment-lod.md#同じばねを使う破断候補を並列に判定できるか)・[初期の重なり](physics/fragment-lod.md#接触を有効にした瞬間に仕事が増える理由)・[破断仕事と判定間隔](physics/fragment-lod.md#破断仕事を共有するときの判定間隔)・[斜めの破断面積](physics/fragment-lod.md#斜めの破断面積を毎回切り直す必要があるか)・[接続表の一括転送](physics/fragment-lod.md#破片の接続表は何回で送るか)・[UVと三角形の再利用](physics/fragment-lod.md#変形のたびにuvと三角形を送る必要があるか)・[ベイクと計算再開](physics/fragment-lod.md#ベイクした座標から計算も再開できるか)・[接触履歴の保存容量](physics/fragment-lod.md#接触履歴を含む保存点は何枚持てるか)・[接触判定の間接起動](physics/fragment-lod.md#接触候補の件数だけ起動すれば速いか)・[彩色の対象圧縮](physics/fragment-lod.md#彩色で接触していない破片を何回調べるか)・[点群の移動先](physics/fragment-lod.md#破片を別の形に集めるとき全点間の距離表は必要か)・[対応表と時刻](physics/fragment-lod.md#時刻を変えるたびに対応表を作る必要はあるか)・[メタボールの有限支持](physics/fragment-lod.md#メタボールで画面全域の評価を省ける条件)・[紙のめくれと分割数](physics/fragment-lod.md#伸びない紙をめくると短く見えるのはなぜか)・[前線の時刻マップ](physics/fragment-lod.md#移動する前線を毎フレーム解く必要はあるか)・[ピン変形と重み](physics/fragment-lod.md#ピンを動かすたびに距離を求め直す必要はあるか)・[経路追従の探索](physics/fragment-lod.md#同じ経路に並ぶ物体ごとに先頭から探す必要はあるか)・[輪郭の始点](physics/fragment-lod.md#閉じた輪郭を変形するとき始点はどこでもよいか)・[再配置のID照合](physics/fragment-lod.md#再配置で元の矩形を何回探すか)・[放射図の面積](physics/fragment-lod.md#穴のある放射図の半径をどう決めるか)・[軌道のキー削減](physics/fragment-lod.md#軌道の形が同じでも速度は違う)・[円筒ラベル](physics/fragment-lod.md#円筒に貼る文字は何列まで見えるか)・[剛体姿勢の転送](physics/fragment-lod.md#剛体の頂点を毎回送る必要があるか)・[格子と元画像のUV](physics/fragment-lod.md#画像の解像度と破片の格子を分ける)・[断面の継ぎ目](physics/fragment-lod.md#破片の断面に格子の継ぎ目を描かないために)・[衝突判定の一括化](physics/fragment-lod.md#衝突判定を一括化したのに遅いとき)・[空間ハッシュと接触順](physics/fragment-lod.md#空間ハッシュで接触順を変えずに済むか)・[接触の彩色と転送](physics/fragment-lod.md#接触グラフを色分けすれば逐次版に戻るか) |
| 物理計算 | [ジェット火炎がノズルの根元から浮き上がるのはなぜ？](physics/combustion-regimes.md) |
| 物理計算 | [風のある延焼は、予熱をどちらへ運ぶ?](physics/wildfire-spread.md) |
| 物理計算 | [風速が近くても粒子の軌跡が変わるのはなぜ？](physics/wind-tracers.md) |
| 物理計算 | [雲底はどこで決まる?](physics/cloud-condensation-level.md)・[湯気の凝結を解かずに済む条件](physics/cloud-condensation-level.md#湯気の凝結を解かずに済む条件) |
| 物理計算 | [帽子の位置を煙の場から測ると、上昇は何で決まる?](physics/cap-tracking.md) |
| 物理計算 | [移流補正の上下限を3成分まとめて求めると速くなるか?](physics/donor-clamp.md) |
| 物理計算 | [炎の中で、すすはどこまで残る?](physics/soot-oxidation.md) |

### 光学

[画素中心の画角と画像端の画角はどう違うか](optics/pixel-center-field-of-view.md)

[床の市松模様からカメラを合わせられるか](optics/checker-camera.md)

[窓の可視透過率の角度比を各波長に掛けてよいか](optics/window-angle-spectrum.md)

[積分球での蛍光再励起](optics/integrating-sphere-fluorescence.md)


[蛍光体の再吸収と再発光](optics/phosphor-reabsorption.md)


[発光面の方向別スペクトル](optics/emission-angle-spectrum.md)


[輝線と有限波長窓](optics/line-window.md)


[放電の衝突消光と光子数](optics/discharge-quenching.md)


[白熱フィラメントの抵抗と調光](optics/filament-resistance.md)


[LED の PWM と発光温度](optics/led-thermal-exposure.md) · [目の散乱と切り替え](optics/ocular-scatter-display.md) · [蛍光灯の温度別実測スペクトル](optics/fluorescent-temperature-spectrum.md) · [蛍光体の残光と周期平均](optics/phosphor-afterglow.md)


| 分野 | ノート |
|---|---|
| 光学 | [雷光を画像の明部だけ明るくして近似してよいか？](optics/lightning-flash.md) |
| 光学 | [瞳孔の面積を4倍にすると、応答も4倍になるか](optics/pupil-directional-sensitivity.md) |
| 光学 | [両眼を平均すると雑音は必ず √2 分の1になるか](optics/binocular-correlated-noise.md) |
| 光学 | [煙を通した光は、なぜ赤くなる？](optics/spectral-smoke.md) |
| 光学 | [火の粉の色は何で決まる？](optics/ember-color.md) |
| 光学 | [温度から炎の色を決めるとき、赤はどこで飽和する？](optics/blackbody-flame.md)・[炎の分光表と芯の遮蔽](optics/blackbody-flame.md#非等温の炎を三波長で保存できるか) |
| 光学 | [水面を横から見ると、なぜ空が映る？](optics/fresnel.md)・[油が浮く水面の二つの境界](optics/fresnel.md#油が浮いた水面を一つの境界で描けるか)・[鏡面反射の行き先が光源なら分岐を省けるか](optics/fresnel.md#鏡面反射の行き先が光源なら分岐を省けるか)・[少ない経路でガラスの弱い反射を残す](optics/fresnel.md#少ない経路でガラスの弱い反射を残せるか)・[気泡の探索と区画の余白](optics/fresnel.md#散乱媒質内の小気泡を探すとき隣の区画も読むか) |
| 光学 | [水底の光の網目を描くとき、光の総量をどう確かめる？](optics/bed-caustics.md) |
| 光学 | [光源を倍の距離に置くと何が 1/4 になる？](optics/radiometry.md) |
| 光学 | [器具の製品差を相関付きで作るには？](optics/led-product-variation.md) |
| 光学 | [測光配光を平面光源に移すとき、全光束をどう保つ？](optics/photometric-area-emitter.md)・[発光むらと鏡像](optics/photometric-area-emitter.md#発光面の中央を明るくすると鏡像は弱くなるか)・[角度色と配光](optics/photometric-area-emitter.md#角度で色を変えても配光を維持できるか)・[配光を保った影の対照](optics/photometric-area-emitter.md#配光を変えずに影だけを比較するには)・[放物面鏡の点近似](optics/photometric-area-emitter.md#放物面鏡で総光束が合えば点近似でよいか)・[上下配光の分離](optics/photometric-area-emitter.md#水平の帯と上半球のどちらを省くと光束を失うか)・[等光束と赤い面](optics/photometric-area-emitter.md#同じ光束で赤い面も同じ明るさになるか)・[発光むらと近接照度](optics/photometric-area-emitter.md#同じ光束でも近接照度は同じか)・[一断面の配光と光束](optics/photometric-area-emitter.md#一断面の配光曲線から総光束は決まるか)・[経年光束と色](optics/photometric-area-emitter.md#経年光束の比から空間と色まで決まるか) |
| 光学 | [水滴が通った跡は、なぜ光るのに向こうがよく見える？](optics/wet-trails.md) |
| 光学 | [NA と波長から回折限界のぼけを画素に落とすには？](optics/diffraction-psf.md)・[ぼけと影位置](optics/diffraction-psf.md#全画面の誤差でぼけを選べるか)・[面光源と光条](optics/diffraction-psf.md#面光源にも星形の光条は出るか)・[位置依存の実測PSF](optics/diffraction-psf.md#位置依存の点像で保存される量)・[散乱光の積分](optics/diffraction-psf.md#広い散乱光の係数をどう積分するか) |
| 光学 | [熱いガスを通すと、なぜ背景がゆらぐ？](optics/heat-haze.md)・[出力解像度とfield解像度の比較](optics/heat-haze.md#出力解像度と内部field解像度の誤差評価点数) |
| 光学 | [爆発の衝撃波は、なぜ輪になって見える？](optics/blast-ring.md) |
| 光学 | [蒸気は、なぜ白く見える？](optics/steam.md) |
| 光学 | [花火の玉は、なぜ輪に見える？](optics/firework-shell.md) |
| 光学 | [口径食と玉ぼけの面積重み](optics/pupil-clipping.md)・[瞳の区間抽選のGPU実測](optics/pupil-clipping.md#瞳の区間抽選は実際の-gpu-で速いか)・[二回反射ゴーストの抽選](optics/lens-ghosts.md)・[ゴーストの時間平均](optics/lens-ghosts.md#ゴーストの時間平均で何が減るか)・[小光源からの追跡](optics/lens-ghosts.md#小さな光源から逆向きにたどる利点)・[反射面別の履歴](optics/lens-ghosts.md#反射面ごとに履歴を分ける理由)・[光源別の履歴と半精度](optics/lens-ghosts.md#二つの光源が交差したら何を分けるか)・[疎な履歴タイル](optics/lens-ghosts.md#空のタイルを省くときの境界と容量)・[未到達光路の探索](optics/lens-ghosts.md#前のフレームで届かなかった光路をどこまで省けるか)・[可変解像度の計算量](optics/lens-ghosts.md#可変解像度で何回の履歴判定を省けるか)・[絞りと入射瞳の半径](optics/pupil-clipping.md#写真レンズの絞り半径を-f2n-にしてよいか)・[色収差と瞳の標本配分](optics/chromatic-pupil.md)・[ピント送りと収差](optics/chromatic-pupil.md#ピントを送るときどの収差を更新するか)・[倍率色収差と歪曲の合成](optics/chromatic-pupil.md#倍率色収差と歪曲を一度の補間で描けるか) |

### 音響

| 分野 | ノート |
|---|---|
| 音響 | [中央パンを通すたびに音量が下がるのはなぜか](acoustics/routing-gain.md) |
| 音響 | [岩場の波音に残響を足すとき、何を響かせる？](acoustics/rock-return.md)・[岩の形から反射経路を求めるには](acoustics/rock-return.md#岩の形から反射経路を求めるには) |
| 音響 | [合成した波音の低音は強すぎるか？](acoustics/surf-spectrum.md)・[滝と波の音量とフレーム数](acoustics/surf-spectrum.md#滝と波で映像のフレーム数を変えても同じ強さで鳴らせるか) |
| 音響 | [流体の場から作った音は、映像の炎の明るさに追従するか？](acoustics/fire-loudness-sync.md)・[帯域からの映像同期](acoustics/fire-loudness-sync.md#音の立ち上がりを映像の何秒に置くか) |
| 音響 | [フィールド駆動の音合成に、波動方程式を解く価値はあるか？](acoustics/wave-equation-or-source-model.md)・[剛壁の検算と回折](acoustics/wave-equation-or-source-model.md#剛壁の検算から端の回折へ) |

### シェーディング

[実測BRDFを使えば同じ部屋の材質になるか](shading/measured-brdf-validation.md)

| 分野 | ノート |
|---|---|
| シェーディング | [透明な粒を建物で隠しつつ粒同士で隠さないには](shading/transparent-depth.md) |
| シェーディング | [テクスチャを平均する前に陰影を計算すると何が変わるか](shading/stochastic-texture-filtering.md) |
| シェーディング | [斜めの床ではレイの幅をそのまま mip に使えるか](shading/ray-cone-footprint.md)・[間接光の mip と参照数](shading/ray-cone-footprint.md#間接光だけ一段粗くすると読み出しは何割減るか) |
| シェーディング | [水面の凹凸を作るのに、立体ノイズを6回読む必要はある？](shading/noise-gradient.md) |
| シェーディング | [透明な三角形の細部を、レイごとの AnyHit なしで判定できる？](shading/opacity-micromap-first-probe.md) |
| シェーディング | [拡散反射で、なぜ π で割る？](shading/lambert.md) |
| シェーディング | [白色炉で粗い金属が暗くなるのはなぜか？](shading/ggx-furnace.md)・[無効方向と探索数](shading/ggx-furnace.md#無効方向を減らせば探索も減るか) |
| シェーディング | [一面で 4% 反射するガラス板は、二面で 8% になるか？](shading/dielectric-layers.md)・[窓の二重像と反射レイ](shading/dielectric-layers.md#平行板の二重像は反射レイ一本で描けるか) |
| シェーディング | [縦糸と横糸の向き、斜入射の陰影](shading/yarn-shear.md)・[毛羽の立体化](shading/yarn-shear.md#毛羽をどこまで形状にするか)・[反射と面内移動](shading/yarn-shear.md#実測反射から布の中の移動距離は分かるか)・[裏面までの探索](shading/yarn-shear.md#隣の三角形と布の裏側をどう見分けるか)・[相対測定の利用](shading/yarn-shear.md#相対測定で移せる材質特性)・[複数辺の追跡](shading/yarn-shear.md#何枚の三角形を越えて布の中を進めるか)・[細分化と接触](shading/yarn-shear.md#布を細分化すると散乱が消えるのはなぜか)・[裏面の探索](shading/yarn-shear.md#裏面を探す前にレイを省けるか)・[折り重なった布の距離](shading/yarn-shear.md#折り重なった布でも裏面探索を省けるか)・[距離表の再利用](shading/yarn-shear.md#裏面までの距離表は全ての面に必要か)・[接続情報の再利用](shading/yarn-shear.md#布の接続情報をどう再利用するか)・[斜めの布](shading/yarn-shear.md#斜めの布の隙間をどう測るか) |
| シェーディング | [波打ち際のどこに環境遮蔽を掛けるとよいか](shading/shore-ao.md)・[粒子深度と谷の遮蔽](shading/shore-ao.md#粒子の深度をならしたら谷だけ暗くなるか)・[視点間での影の比較](shading/shore-ao.md#視点を変えたとき影が一致するか) |
| シェーディング | [遮蔽・粗さ・金属度の画像は、いつ1回で読める？](shading/orm-texture.md)・[画像ごとのUV変換](shading/orm-texture.md#異なる画像のuv変換も共有してよいか)・[画像を複数材質で共有する費用](shading/orm-texture.md#同じ画像を二つの材質から参照すると何を省けるか) |
| シェーディング | [粗さを上げると、なぜハイライトが広がる？](shading/roughness.md)・[粗さ下限で失う区別](shading/roughness.md#粗さの下限でどの材質が同じ幅になるか) |
| シェーディング | [横から見た水面で、奥行き方向のさざ波だけがちらつくのはなぜ？](shading/water-footprint.md)・[4点から2点へ](shading/water-footprint.md#4点から2点に減らすとき何を揃えるか) |
| シェーディング | [2D の砂に奥行きを付けると、なぜ着地で粒が跳ね戻る？](shading/particle-depth.md) |
| シェーディング | [同じ HLSL を D3D12 と Vulkan で動かすとき、何がずれる？](shading/hlsl-cross-api.md) |
| シェーディング | [CPU を GPU より先に進めるとき、何をフレームごとに分ける？](shading/frame-in-flight.md)・[常駐描画の交互測定](shading/frame-in-flight.md#常駐描画の比較で初回を除くだけで十分か)・[鏡の再投影](shading/frame-in-flight.md#鏡の奥はどの深度で再投影するか)・[再投影の履歴と転送](shading/frame-in-flight.md#再投影の履歴を残すと転送はどれだけ減るか)・[描画と表示の回数](shading/frame-in-flight.md#描画が毎秒100回なら画面も100回更新されるか)・[最大標本の除外](shading/frame-in-flight.md#最も明るい標本を除くと何がわかるか)・[休止画素の再評価](shading/frame-in-flight.md#休止した画素をいつ再評価するか)・[補正量と追加標本](shading/frame-in-flight.md#デノイズの補正量で追加標本を配れるか)・[木目と織り目の評価](shading/frame-in-flight.md#木目を残せたかどう測るか)・[高輝度外れ値と平滑化](shading/frame-in-flight.md#分散が大きいほど隣の色を混ぜてよいか)・[GPU平均と適応停止](shading/frame-in-flight.md#最後の画像だけを読み戻せば速くなるか)・[描画先の二重化](shading/frame-in-flight.md#描画先も二重化するとどの待ちを外せるか)・[転送元の再利用と専用キュー](shading/frame-in-flight.md#転送先だけを増やしてもコピー専用キューが効かないのはなぜか)・[画像加算と次の描画](shading/frame-in-flight.md#読み戻した画像の加算を次の描画に重ねると速くなるか)・[別キューへの読み戻し](shading/frame-in-flight.md#読み戻しを別キューへ移すと何が重なるか)・[先行枠と保存待ち](shading/frame-in-flight.md#先行する枠を増やすと保存待ちは消えるか)・[並列保存と画像の複製](shading/frame-in-flight.md#並列保存で画像の複製を省くには)・[画面提示の省略](shading/frame-in-flight.md#オフライン出力で画面提示を省く条件) |
| シェーディング | [解析的な球と床で映り込みを描くとき、反射ベクトルの向きはどっち？](shading/analytic-reflections.md) |
| シェーディング | [ソフトウェアパストレースで夕景をアップレーティングするとき、何を揃える？](shading/path-traced-cinematic.md) |
| シェーディング | [シェーダーにシーンを直書きせず、Houdini/Blender クラスの CG を扱うには？](shading/generic-renderer-architecture.md)・[異種コアとキュー分割](shading/generic-renderer-architecture.md#共有カウンタの更新が減れば異種コアで速くなるか)・[CPUのタイル取得とワーカー支援の実測](shading/generic-renderer-architecture.md#cpuのタイル取得を何枚ずつにするか) |
| シェーディング | [SEM 風の見た目を上げるとき、どの効果がどれだけ効く？](shading/sem-quality.md) |
| シェーディング | [曲げた梁の曲がりを、色でどう読む？](shading/curvature-color.md) |
| シェーディング | [岩の割れ目が黒い線に見えるのはなぜ？](shading/rock-seams.md) |
| シェーディング | [亀裂の表示を、木から網へ広げるには？](shading/crack-network.md) |
| シェーディング | [応力場を板の上に薄く重ねるには？](shading/stress-field-overlay.md) |
| シェーディング | [イベントから粉塵や火花を出すとき、乱数は何に結びつける？](shading/event-particles.md) |

### 色管理

| 分野 | ノート |
|---|---|
| 色管理 | [値の種類に合わせて色のランプを選ぶには？](color/field-maps.md) |
| 色管理 | [SDR 動画の RGB を、どの信号へ変換する？](color/video-signals.md) |
| 色管理 | [エフェクトの RGB 値は、どの空間の色か？](color/color-management.md)・[3D LUTの棄却費用](color/color-management.md#棄却する3d-lutの全格子を変換する必要はあるか)・[格子候補間の応答共有](color/color-management.md#格子の候補を変えるたびに軸の応答を測り直す必要はあるか)・[ICC変換器の再利用](color/color-management.md#格子の大きさを変えるたびにicc変換器を作り直す必要はあるか) |
| 色管理 | [HDR の RGB を SDR の色域へ収めるとき、何を保つ？](color/output-gamut.md)・[狭帯域で負の成分を切ると](color/output-gamut.md#狭帯域の光は広色域でも負になる) |

### パーティクル

| 分野 | ノート |
|---|---|
| パーティクル | [SPH と PBF を同じ格子で比べると、何がどこまで一致する？](particles/sph-particle-fluid.md) |
| パーティクル | [粒子の回転属性でスプラットを伸ばすと何が変わる？](particles/anisotropic-splats.md) |
| パーティクル | [時間方向のサンプル再利用で、窓平均とリザーバはどう違う？](particles/temporal-reservoirs.md) |
| パーティクル | [PIC/FLIP を粒子と格子の両方で持つと、何がうれしい？](particles/pic-flip-grid-fluid.md) |
| パーティクル | [粒子の密度場から閉じた表面を出すには？](particles/marching-tetrahedra.md) |

## ArtifactStudio の公開資料から

設計資料に登場する考え方を、簡単な計算例で掘り下げる。数値は説明用に設定したもので、アプリの実測値や既定値とは区別している。

| 分野 | ノート |
|---|---|
| 光学 | [ピントの前後で、なぜボケを分ける？](optics/coc.md)・[絞りの層化](optics/coc.md#絞りの層化で画像誤差も減るか)・[薄レンズの瞳位置の共有](optics/coc.md#瞳の位置を画面全体で共有できるか)・[分割描画と撮影ノイズ](optics/coc.md#分割描画ではセンサーノイズをいつ加えるか)・[円盤ぼけの離散化](optics/coc.md#円盤ぼけは半径を変えるたびに変わるか) |
| シェーディング | [塗装の上に透明な膜を足すと、下地はどう見える？](shading/coat.md) |
| 色と露出 | [白の基準を 4 にすると、明るさ 8 はどうなる？](color/reinhard.md) |
| 画像処理 | [HDR の時間平均で、静かな絵と残像をどう見分ける？](image-processing/temporal-hdr.md) |
| 画像処理 | [新しい描画オプションを全シーンで組み合わせても壊れない？](image-processing/scene-sweep.md) |
| 画像処理 | [PNG を無圧縮で書くと何を損する？](image-processing/png-deflate.md) |
| 画像処理 | [8 ビットと 16 ビットの PPM で、どこまで差が残る？](image-processing/hdr-ppm-precision.md) |
| 画像処理 | [PFM の scale は画素値に何回掛ける？](image-processing/pfm-scale.md)・[行単位の出力](image-processing/pfm-scale.md#画素ごとに書く必要はあるか) |
| 画像処理 | [デバッグパスを分けて出すとき、何を同じにする？](image-processing/debug-passes.md)・[散乱回数と再合成](image-processing/debug-passes.md#散乱回数で再合成するには)・[下地と塗膜の分離](image-processing/debug-passes.md#ニスの下地と塗膜を分けるには)・[光源別の反射調整](image-processing/debug-passes.md#光源別に反射だけを変えるには)・[同じ標本のデノイズガイド](image-processing/debug-passes.md#描画と同じ標本のガイドを作るには) |
| 画像処理 | [指数トーンマップとフィルミック、どちらが映像向き？](image-processing/tone-curve.md)・[実写HDRとの比較](image-processing/tone-curve.md#実写の室内も平坦に見えるか) |
| 画像処理 | [8ビットに丸めるとき、段差はどう散らす？](image-processing/dither.md) |
| 画像処理 | [補助チャンネルを後のパスと共有するとき、何が壊れる？](image-processing/alpha-channel-contamination.md) |
| 画像処理 | [縦横を半分にして描くと、どの計算が 75% 減る？](image-processing/guided-upscale.md) |
| 画像処理 | [同じ出力サイズで、輪郭の階段を減らすには？](image-processing/supersample.md) |
| 画像処理 | [ヘッドレスのキャプチャを両 API で比べるとき、何を揃える？](image-processing/headless-capture.md) |
| 画像処理 | [炎をアニメ調にするには？](image-processing/anime-look.md) |
| 画像処理 | [5×5の膨張は何回の比較で済むか](image-processing/rectangular-morphology.md) |
| 画像処理 | [4Kの10ビット映像をGPUで受け渡すと何バイト省けるか](image-processing/hdr-interop.md) |
| 画像処理 | [DCTのために信号を2倍に伸ばす必要はあるか](image-processing/dct-permutation.md)・[320点DFTの分割](image-processing/dct-permutation.md#320点なら何点のfftに分けるか)・[FFTの段間転送](image-processing/dct-permutation.md#fftの段間転送はどこまで省けるか)・[4Kの分割](image-processing/dct-permutation.md#4kの1行が共有メモリに収まらない場合)・[列FFTの転置](image-processing/dct-permutation.md#列fftで転置を戻す費用)・[基数4の回転因子](image-processing/dct-permutation.md#基数4で回転因子を共有すると何が減るか)・[帯域通過の融合](image-processing/dct-permutation.md#帯域通過でスペクトルを何回読み書きするか)・[行FFTでの転置](image-processing/dct-permutation.md#行fftの4出力をそのまま転置できるか)・[基数5の出力対](image-processing/dct-permutation.md#基数5の出力を対にすると何を共有できるか)・[初段と読み込みの融合](image-processing/dct-permutation.md#基数4の初段を読み込み時に計算できるか)・[初段のバンク分散](image-processing/dct-permutation.md#基数4の出力を並べ替えるとバンクの偏りは減るか) |
| 画像処理 | [発光する噴流の中心線を、画像からどう測る？](image-processing/plume-centerline.md) |
| 画像処理 | [3×3の中央値は列ごとの順序を使い回せるか](image-processing/median-nine.md) |
| 画像処理 | [動画マスクを4枚ごとに推論すると何枚省けるか](image-processing/sparse-mask.md) |
| 画像処理 | [発光している場所が小さいとき、どこまでぼかせばよい？](image-processing/blur-bounds.md) |
| 画像処理 | [GPUから動画を渡すとき、何バイト減らせる？](image-processing/video-transfer.md)・[コピーと描画の重複時間](image-processing/video-transfer.md#コピーと描画の重複時間はどう数えるか)・[グレー4画素の転送](image-processing/video-transfer.md#グレー画像を4画素ずつ渡すときの損益分岐点)・[RGBの直接変換](image-processing/video-transfer.md#rgbの詰め替えを転送用メモリで直接行うと何が減るか)・[圧縮後の色指定](image-processing/video-transfer.md#ハードウェア圧縮で色の指定はどこまで残るか)・[共有面の再利用](image-processing/video-transfer.md#gpuで渡すときにコピーと待機はどこに残るか)・[循環面の検査](image-processing/video-transfer.md#循環バッファで時間の順番をどう検査するか)・[4Kの中間面](image-processing/video-transfer.md#4k書き出しで中間のrgba面を省くとどうなるか)・[一時領域の共有](image-processing/video-transfer.md#3系統のぼかしで一時領域を共有できるか) |
| 画像処理 | [補間表を小さなニューラルネットにすると何が減る？](image-processing/curve-cost.md)・[加熱曲線の次元削減](image-processing/curve-cost.md#加熱時間と大きさを別々に学習する必要はあるか)・[予測液面の総量補正](image-processing/curve-cost.md#液面の予測で毎時刻の総和を省けるか)・[混合精度と表面誤差](image-processing/curve-cost.md#混合精度にしてからどこで誤差を測るか)・[多次元化と精度](image-processing/curve-cost.md#条件を増やすと近似の順位は変わるか)・[乳白球のGPU計測](image-processing/curve-cost.md#乳白球の表面を補間表とネットで置き換えると速いか) |
| 画像処理 | [スクリーン合成で、白い部分だけ光量の誤差が消えるのはなぜ？](image-processing/screen-error.md) |
| 物理計算 | [布の辺の長さを守っても、なぜ形が崩れる？](physics/cloth.md) |

## 計算の節約量から探す

| 題材 | 何がどれだけ減る？ | 根拠 |
|---|---|---|
| [分光照明の比較](transport/spectral-path-states.md)・[色票と光源の視感積分](transport/spectral-path-states.md#光源の視感積分を揃えても色票は同じ明るさになるか)・[輝線の重点抽選](transport/spectral-path-states.md#細い輝線を重点抽選すると何が起こるか)・[混合光と重点率](transport/spectral-path-states.md#混合光で同じ重点率を使えるか)・[分光パスの帯域と総量](transport/spectral-path-states.md#分光パスの帯域を足すと総量になるか) | 2条件で経路生成を 2N 本から N 本へ。白と4材質の1回反射を保つ積分は401点から最大15点へ | 経路を共有できる条件と離散和の試算 |
| [粒子の座標の量子化](physics/particle-storage.md) | 100 万点の座標は 12 MB から 6 MB に半減。識別子と整列を含む例では 25% 減 | 記録形式と丸め誤差の試算 |
| [投影画像への直接描画](physics/shared-field.md#投影画像が必要な場合もコピーを減らせる) | 画像用の容量を 64 MiB から 32 MiB に削減。コピーの読み書きも計 64 MiB 減 | 仮の画像寸法と形式による試算 |
| [観測する面だけ送る](physics/shared-field.md#観測する面だけ送ると何が減る) | 1 枚あたり 17 MiB から 1 MiB に減少（約 94.1% 減） | 仮の画像寸法と画素形式による試算 |
| [色調補正の融合](image-processing/grade-fusion.md)・[色差測定の打ち切り](image-processing/grade-fusion.md#色差の測定はどこで打ち切れるか)・[画像の常駐順と再転送](image-processing/grade-fusion.md#常駐できない画像はどの順で外すと転送が減るか)・[マスクの境界を保つ融合](image-processing/grade-fusion.md#ぼかす前のマスクを中心だけで評価できるか)・[動的な露出とコンパイル回数](image-processing/grade-fusion.md#露出を動かすたびに融合し直す必要があるか)・[分岐で融合を止める条件](image-processing/grade-fusion.md#分岐があるときどこで融合を止めるか)・[ぼかしとSobelの共有](image-processing/grade-fusion.md#ぼかしとsobelを融合すると何回余計にぼかすか)・[合成を重ねるとき何枚をGPUに送るか](image-processing/grade-fusion.md#合成を重ねるとき何枚をgpuに送るか)・[自動ホワイトバランスの集計と適用](image-processing/grade-fusion.md#自動ホワイトバランスはどこまで融合できるか)・[8ビットの表と途中の丸め](image-processing/grade-fusion.md#8ビットの表を合成すると途中の丸めも残せるか) | 独立パスの全面往復 32 B/画素を省略。4K で7効果の追加時間中央値は独立 +0.621 ms、融合 +0.014 ms | 転送量は論理値、時間は同一フレーム対差の GPU 実測 |
| [地形上の間接光を共有](transport/surface-probes.md) | 交点数により光線が75%増から56.25%減まで変化 | 更新と再計算を含む試算 |
| [低解像度の照明と拡大](image-processing/guided-upscale.md) | 照明対象の画素は 75% 減、全体の時間は例で 10% 減 | 直列処理を仮定した試算 |
| [階調曲線の近似](image-processing/curve-cost.md) | 係数は 1,028 B から 68 B に約 93.4% 減 | 近似精度が異なる場合の容量の試算 |
| [ぼかしの処理範囲](image-processing/blur-bounds.md)・[縮小と常駐ページ数](image-processing/blur-bounds.md#縮小表示すれば常駐ページ数も減るか)・[ページ予算とミップ段](image-processing/blur-bounds.md#ページ予算に収めるには何枚の画像を粗くするか)・[遅延したページ要求](image-processing/blur-bounds.md#遅れて届くページ要求はどれだけ使えるか)・[スクラブ停止後の詳細表示](image-processing/blur-bounds.md#スクラブ中の転送を止めると何枚で詳細表示に戻れるか)・[詳細ページの転送順](image-processing/blur-bounds.md#詳細ページは面積の大きい順に送るべきか)・[三枚の出力と更新履歴](image-processing/blur-bounds.md#出力を三枚で回すと更新量は三倍になるか)・[タイル境界の余分な更新](image-processing/blur-bounds.md#タイル境界をまたぐと何画素余計に更新するか)・[更新領域の形と分離順](image-processing/blur-bounds.md#横長の更新領域では縦と横のどちらを先にぼかすか)・[横帯の行バッファ](image-processing/blur-bounds.md#横帯ごとに行を保存すると何が減るか)・[差分更新の余白](image-processing/blur-bounds.md#差分更新でなぜ半径の2倍の余白を読むか)・[測定結果の再利用](image-processing/blur-bounds.md#測定したしきい値を何回再利用できるか)・[しきい値の測定費用](image-processing/blur-bounds.md#部分更新のしきい値を測る費用は回収できるか) | 6パスの評価数が786,432画素から56,140画素へ約92.9%減 | 仮の発光範囲による試算 |
| [ぼかしの再利用](image-processing/reuse-cost.md) | 4 回利用で生成回数は 75% 減、保存費込みのコストは 18.8% 減 | 仮の費用による計算例 |

## 読み進め方

- **光の量を追う**　[距離と照度](optics/radiometry.md) → [拡散反射](shading/lambert.md) → [サンプリング](transport/sampling.md)
- **映り込みを追う**　[水面の反射](optics/fresnel.md) → [微小面と粗さ](shading/roughness.md)
- **動きを追う**　[ばねのエネルギー](physics/integration.md)から、時間刻みと安定性を考える。

## 次に調べたいこと

- RGB 各成分と輝度に曲線を適用したときの色の違い
- 霧の中で光の筋が見える条件
- 拘束条件の反復回数と時間刻みの関係
- 応力波の自由端反射が分離を変える条件
- 破片の接触数を減らす LOD の設計

書き足すときは「疑問 → 前提 → 式や観察 → 参考資料」を目安に、短いメモから始める。


[LED の波長別温度変化](optics/led-spectral-thermal-bands.md)・[整数の標本数に累積光量を合わせる](optics/led-spectral-thermal-bands.md#整数の標本数に累積光量を合わせる)
