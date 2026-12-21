[目次](../README.md) / 光学

# 熱いガスを通すと、なぜ背景がゆらぐ？

GPUシェーダーへ移す際の最適化知見は[production rendering study](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md)に追記している。現時点でshader variantをコンパイルできてもGPU runtimeは未計測なので、静的命令数やbinary sizeだけから速度を結論しない。

縮約区間で係数を最小最大誤差fitした周期sin近似は通常[-64,64] radiansの100万点で7次/9次最大誤差3.19e-6/2.66e-6、60fpsの2秒road画像では最終8-bit画素差が最大3/2画素だった。一方、[-1e6,1e6]ではrange reductionがfloat32精度を失い両近似とも最大誤差0.0588となった。入力位相の上限を管理し、compiler static sin除去をGPU高速化とみなさず実機timestampで比較する。

HLSLのnoise advectionを`flowY=time*34*heat`から一様`time*34`へ変えると、per-active-pixelの式からheat乗算が1つなくなった。DXILは4 byte、SPIR-Vは20 byte縮んだが、静的intrinsic callsiteは同じでruntime速度は不明。6形状の出力画像差は最大MAE 0.0124 code/255、road動画のフレーム差分p95は最大0.026px。流れと局所熱量の関連が弱くなるので画質比較が必要。[画像と記録](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#熱重み付き上昇流と一様上昇流)

短尺loopには全時間位相へ`τ=T/(2π) sin(2πt/T)`を渡すと、2/4/8秒periodでCPUの開始・終了変位一致、端部frame-step mismatch p95最大0.00136pxとなった。linear timeを切る場合はdisplacement p95 3.89〜11.41px。flowとnoise全体が周期途中で逆行するのでloop向け演出に限定され、steady convection表現とは用途が違う。HLSL static sin callsiteが4→5、binaryも増えGPU測定なし。[renderと評価条件](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#短い熱揺らぎループの時間位相)

source UVの画面外率は6 heat mask×強度18/32/64pxで、各mask内の最大5.25%（64px）だった。edge fadeまたはout-of-bounds displacement fallbackはedge band差を少し下げる一方、DXIL/SPIR-V binaryを増やし、GPU時間は未測定。通常strengthではclamp維持が妥当そうで、画面境界を使う素材で局所比較する。[render sheetと計測](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#画面端でsource-uvがclampされる頻度)

procedural noise spatial frequencyのNyquist boundはmin noise scale floorに依存する。現行floor 0.45はscale3pxでも最短carrier波長約64.5pxを保ち、1/16 field factorまでcarrierのNyquist範囲内。一方floor 0.1ではscale3px波長15.6pxとなり、1/8・1/16 fieldでactive displacement error p95 2.54/4.81px。mask edgeはこのcarrier Nyquist評価に含まれず、粗いfieldで別にぼけるのでfull-res合成や境界保持が必要。[詳細と再現結果](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#noise-field解像度とprocedural周波数上限)

noise octave ablationでは3横成分+縦1成分の4 Sin callsiteから縦成分だけ落とすと3 callsiteとなり、DXIL/SPIR-V binaryが92/204B小さくなった。road画像MAEは0.013 code、frame displacement error p95は0.54px。2横+縦の代替より3横を保つ方がreference構造に近い。ただし項削除はnoise energyも変え、静的削減はruntime改善を証明しない。[比較結果](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#noise成分別の画質とsin-callsite)

R8 road heat maskでcull thresholdを1/255にすると8px tile active listが554→490へ減るが、support pixel 2,154個を省き、8-bit render差が最大1 code/462 pixels出た。他5 morphologyにはtile savingsなし。strict parityにはepsilon=0、半透明road tailが許容されdispatch費が支配的ならだけ候補。threshold shader binaryは増えGPU測定なし。[cull threshold実験](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#tile-cullで微小heat-supportを省く場合)

実GPU測定向けにfull-screen対copy+cull+indirect compositeを、pass別およびend-to-end GPU timestampで比較するprotocolとCSV analyzerを追加した。adapter/driver/API、固定条件、warmup、paired-block bootstrapと画像parityを記録する。現workspaceにはphysical GPU、`/dev/dri`、Vulkan ICD/D3D12 runtimeがないため、timing CSVや性能結論はまだない。[protocol](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/gpu-benchmark-protocol.md)

炎の向こう側の背景が、輪郭を揺らしながら歪んで見える。温度場はすでに計算で持っているので、描画の段階だけでこの揺れを足したい。流体の状態や観測値は変えない。

## 屈折を位相スクリーンとして扱う

空気の屈折率は温度が上がると小さくなる。高温のガスが画面の一部を覆うと、そこを通る光の方向がわずかに曲がり、背景の見かけの位置がずれる。ここでは厚みのある媒体を光線追跡せず、薄い位相物体として扱う。

**物理法則として使うのは次の一点だけ**。薄い位相物体では、出る光の角度の変化は位相の勾配に比例する。位相を視線方向の熱の積分で置く。

$$
P(x,y)=\int H(x,y,t)\,dt,\qquad \mathbf{d}\propto \nabla P
$$

$P$ は密度ではない。熱のない場所では $P=0$ なので、冷たい煙や竜巻では画像が変わらない。これはこの近似の都合のよい性質で、実際の冷たい気体が完全に屈折しないという意味ではない。

## 実装上の近似

[PyroLab の CPU レンダラー](https://github.com/lagmajin/PyroLab/commit/6c7b63f126aa2b82c0acf101965b8bcbf7cc7c0) では、直交カメラの各行が一定の高さに対応する事実を使う。画面を 4 画素おきに粗く切り、各点で視線に沿って温度を補間しながら積分して $P$ を作る。$P$ の最大値 $P_{\max}$ で正規化し、$q=P/(P_{\max}+\epsilon)$ とする。

$$
\mathbf{d}=s\bigl(2\nabla q+0.6\,q\,\mathbf{w}\bigr),\qquad
\mathbf{w}=\bigl(\sin(0.045y+1.7\tau)+0.5\sin(0.031x-1.1\tau),\;
\cos(0.038x-1.3\tau)+0.5\cos(0.027y+0.9\tau)\bigr)
$$

$\tau=0.07\times\text{frame}$、$s$ は描画設定（0〜2）。$\nabla q$ の項が輪郭のレンズ効果、$q\mathbf{w}$ の項が高温部全体の揺れを担当する。元画像を双線形に再サンプルし、$|\mathbf{d}|<0.01$ 画素なら元の画素をそのまま写す。粗い位相と補間で、追加の格子やパスは不要である。

正規化は**映像用の調整**であって物理的なスケールではない。熱の絶対量が変わっても変位の上限は数画素に留まる反面、弱い火元でも同じ強さで揺れる。$P_{\max}$ がほぼゼロなら処理自体を省略する。

## 観察した数値

横 32、24 ステップ、拡大 3 の炎で、元画像と `--haze 1`／`--haze 2` の画像を比べた。平均絶対差はそれぞれ 0.992/255 と 1.914/255。2 以上ずれた画素の割合は 7.03% と 9.04%。最大差は 110 と 169 で、高温部の鋭い輪郭に集中する。全体としては控えめで、$s$ を 2 にすると揺れがはっきりする。

揺れの時間周期も $s$ とは独立に決めている。主項の角周波数は $0.07\times1.7=0.119$ rad/フレームなので約 52.8 フレーム、30 fps なら約 1.76 秒。副項は約 81.6 フレーム（約 2.72 秒）。これらは乱流の物理的な時間発展ではなく、見た目で選んだ値である。

## ビューアでは、どこに位相を置く？

オフラインのレンダラーは温度場を直接読めるが、WebGL のビューアはレイマーチの途中で得た値を画面にしか出せない。そこで一度オフスクリーンに描き、フラグメントシェーダーの出力のアルファ成分へ視線方向の熱の積分 $H$ を入れる。通常の不透明表示ではアルファを使っていないので、色を変えずに運べる。

$$
\alpha=1-\exp(-4H),\qquad
\mathbf{d}=s\left(\Delta\alpha\begin{pmatrix}0.3S_y\\0.3S_y\end{pmatrix}
+\alpha\,\mathbf{w}\,0.006S_y\right)
$$

$S_y$ は画面の高さ（画素）、$\Delta\alpha$ は左右・上下 5 テクセル離れた値の差。$H$ の最大値で割らないため、強い火元ほど飽和して勾配が平らになりやすい。CPU 版の正規化との違いで、こちらも映像用の調整である。2 パス目の双線形サンプルだけで、格子や追加の計算は要らない。

## 温度場なしの2D画像で、どこまで試せる？

温度ボリュームを持たない画像エフェクトの試作では、熱源の形をスクリーン上のマスク $M$ として置き、ノイズ場で背景座標をずらせる。これは位相勾配から偏向を出す上のモデルとは別の、動きと調整範囲を確かめるための映像用近似である。

`heat-haze-2d` の Canvas 試作では、道路上の熱源マスクと画面位置からの遠近近似を掛け合わせる。

$$
g(x,y)=\operatorname{clamp}\left(\frac{y-y_0(x)}{150},0,1\right)
\exp\left[-\left(\frac{x-x_h}{\sigma}\right)^2\right],\qquad
z=\operatorname{clamp}\left(\frac{y-260}{280},0,1\right)
$$

$$
m_z=1-d\left[1-(0.34+0.66z)\right],\qquad M=g m_z
$$

ここで $y_0(x)$ は道路の遠近に合わせた熱源開始位置、$x_h$ は熱源の中心、$\sigma$ は熱源の広がり、$d\in[0,1]$ は深度の影響量である。ノイズの搬送はコード中の複数の正弦波を重ね、時刻に応じてY座標を移動させる。変位は

$$
\Delta x=\operatorname{round}(A M n),\qquad
\Delta y=\operatorname{round}\left(0.12 A M\sin(0.025x+1.8\phi)\right)
$$

で作り、Canvas は $(x+\Delta x,y+\Delta y)$ の背景色を現在位置へ再サンプルする。デモの初期値は $A=8$ px、揺らぎスケール 28 px、上昇速度スライダー 42/100、熱源幅 30/100、$d=0.65$。画面位置から作る $z$ は道路シーン専用の奥行き代理変数で、深度画像の代わりにはならない。別のカメラや構図では、深度マップかシーンに応じた距離マスクが必要になる。

この分解から他の画像エフェクトにも使える設計上の要点は、**形状マスク・時間変化する変位場・深度減衰を独立した調整項として保つこと**である。マスクだけを差し替えて炎、排気、陽炎の領域を変えたり、深度減衰を無効にして2D基準画像と比較したりできる。反面、この試作は $\nabla P$ を計算していないので、熱源境界のレンズ状の偏向は物理モデルから得られない。位相勾配由来の輪郭変位とノイズ搬送由来の沸き立つ動きを別項として加えるのが次の比較になる。

観察は 960×540 Canvas のプレビュー画像と初期スライダー値で行い、画素差やフレーム時間は計測していない。従ってこの設定値は再現用の初期条件で、品質・性能の一般的な推奨値ではない。

## マスク勾配とノイズを同じ変位上限で混ぜる

輪郭のレンズ効果と時間ノイズの搬送を比較するため、Canvas 試作に輪郭レンズ成分 $\lambda$（0〜1）を加えた。滑らかな熱源マスクを

$$
A(x,y)=v(x,y)\ell(x),\quad
v=\operatorname{clamp}\left(\frac{y-y_0(x)}{150},0,1\right),\quad
\ell=\exp\left[-\left(\frac{x-x_h}{\sigma}\right)^2\right]
$$

とし、その解析的な勾配のうち、マスク遷移の内側では $\partial_y v=1/150$、$\partial_x v=-y_0'(x)/150$ を使う。$\ell$ の微分は $\partial_x\ell=-2(x-x_h)\ell/\sigma^2$。深度係数は勾配全体へ乗じ、深度係数自体の微分は含めない。勾配方向を単位化し、強さを $\min(1,36|\nabla A|)$ に制限すると、境界変位 $\mathbf{e}$ は画面スケールに依存しない範囲に収まる。

ノイズ成分 $\mathbf{n}$ も各成分を $[-1,1]$ に制限してから、変位を

$$
\Delta\mathbf{x}=\operatorname{round}\left(S\left[(1-\lambda)\mathbf{n}+\lambda\mathbf{e}\right]\right)
$$

とする。$S$ は最大変位（px）。$\lambda=0$ はノイズのみ、1 はマスク勾配のみ、0.5 は半分ずつで、各モードを同じ上限 $S$ で比較できる。勾配振幅の係数 36 はこの解像度とマスク幅で選んだ映像用ゲインで、物理定数ではない。

### 固定フレームの画素比較

960×540 の手続き的な道路画像で、$S=8$ px、揺らぎスケール 28 px、速度スライダー 42/100、熱源幅 30/100、深度影響 65%、時刻 1.2 秒を固定して、ノイズのみと勾配のみ、50:50 合成の PNG を比較した。ノイズのみを基準にした差は次の通り。

| 条件 | 全 RGB 成分の平均絶対差 | いずれかの成分が 2/255 を超えた画素 | 最大差 | 差が出た範囲 (x,y) |
| --- | ---: | ---: | ---: | --- |
| 勾配のみ | 0.111/255 | 0.160% | 177/255 | (417,316)–(544,539) |
| 50:50 合成 | 0.082/255 | 0.091% | 177/255 | (420,316)–(539,539) |

これは1フレームの画像差であり、時間的な自然さや性能の計測ではない。差の範囲は道路上の熱源マスクに重なり、平均差は小さい一方、最大差は道路の明暗境界のような高コントラスト箇所で発生した。したがって境界勾配は局所的な像の曲がりを足すが、今回の設定だけで画面全体に強い揺らぎを作るわけではない。係数 36 やマスク幅を変えた比較、実写背景、実深度マップによる評価は未実施。

## 実深度画像と画面位置近似を切り替える

2.5D のスクリーンスペース効果では、深度の意味と向きを入力で明記する。Canvas 試作では RGB の加重値 $Y=0.2126R+0.7152G+0.0722B$（各成分は0〜1）にアルファ $\alpha$ を掛け、深度マスク $z=Y\alpha$ として読む。既定の `ImageDataSettings` では `ImageData` はsRGB符号値なので、この加重値は線形光の物理輝度ではなく、試作で使う表示値ベースのマスク代理である。測光上の相対輝度が必要ならsRGBを線形化してから係数を掛ける（[色管理ノート](../color/color-management.md)）。白を手前（$z=1$）、黒または透明を奥（$z=0$）とする。マスクの減衰は $m_z=1-d[1-(0.34+0.66z)]$。深度画像を指定しない場合は画面位置から $z=\operatorname{clamp}((y-260)/280,0,1)$ を作る。これは道路構図に限った代理値で、物体境界や遮蔽を推定するものではない。

背景と深度画像を別々に 960×540 へ中央 cover crop するため、対応する画像は同じ構図とアスペクト比でなければならない。画像サイズだけを揃えても、別々のcropやカメラ位置なら深度の境界がずれ、前景保護が誤った位置へかかる。深度なしの既定動作を残すと、同一の背景で画面位置代理とマップ入力を直接切り替えられる。

### フォールバック式との一致確認

背景には手続き生成した道路シーンを用い、式 $z=\operatorname{clamp}((y-260)/280,0,1)$ を8-bitグレースケール画像（960×540）にしたサンプルを読み込んだ。時刻1.2秒、強度8px、深度影響65%、その他の初期値を固定し、未指定時の画面Y近似とマップ入力を比較した。RGBA値2,073,600個のうち54個が変わり、最大差は2/255。差は8-bit量子化による丸めだった。

この比較は、入力経路と同じ深度式のフォールバックが一致することを確かめただけで、実写の深度マップが奥行き表現を改善する証拠ではない。別形状の深度マップ、対応する実写背景、前景輪郭上の差は未評価。サンプル画像は [heat-haze-2d の道路深度](https://github.com/lagmajin/heat-haze-2d/blob/main/assets/sample-road-depth.png)。

## 熱源マスクを差し替えても勾配を揃える

熱源領域は背景画像と別のグレースケール・レイヤーにできる。ここでは画像の加重RGB値とアルファの積を、意図的な熱源マスク値として読む。sRGB符号値から作るマスク値は放射量ではないため、物理的な光量を表す入力に使うなら線形化後の値を使う。深度レイヤーと同じ位置・画角にそろえる。手続き的なマスクと画像マスクで勾配計算を分けると入力経路の違いが効果の違いに混ざるため、両者を共通の8-bitマスク表現にして中央差分を取る。

960×540の道路シーンで、式から作った道路熱源マスクを画像として読み込む前後を、時刻1.2秒・既定スライダー値で比べた。最初はRGBAチャンネル80,685個が変わり、最大差165/255だった。共通の中央差分を使った後も77,505チャンネル、最大141/255が変わった。調べると既定背景だけに固定した装飾グローと、連続値の既定マスク対8-bit画像マスクの差が残っていた。固定グローを外し、既定マスクも8-bit化した後は29チャンネル、最大5/255まで下がった。

この結果から、描画比較にだけ存在する固定オーバーレイは入力モード間の差を誤って大きく見せるため、マスクに追従させるか比較から除外する。既定場と画像入力で量子化、補間、勾配フィルターをそろえることも重要である。差は滑らかなマスクの読み替え誤差を示すもので、他の画像やマスクで同じ数値になる保証はない。サンプルは [heat-haze-2d の道路熱源マスク](https://github.com/lagmajin/heat-haze-2d/blob/main/assets/sample-road-heat-mask.png)。

### 透明PNGを同じ熱源マスクとして読む

透明領域の RGB は画像編集ソフトや書き出し設定によって白のまま残ることがある。RGB だけを読むと透明な箇所を熱源と誤認するため、輝度にアルファを掛ける。アルファ形式の確認用画像では RGB を白に固定し、グレースケールマスクの値をアルファに入れた。通常のグレースケール画像との比較は、960×540、時刻1.2秒、強度8px、揺らぎスケール28px、速度42/100、熱源幅30/100、深度影響65%、輪郭勾配50%で行った。レンダリング出力のRGBAチャンネル差は0だった。

この確認はCanvas入力経路でアルファが意図どおり効くことを示す。アルファを単独の熱源値にしたい素材では意味が異なるので、入力仕様として「輝度×アルファ」を明示する。アルファ版サンプルは [heat-haze-2d の道路熱源マスク](https://github.com/lagmajin/heat-haze-2d/blob/main/assets/sample-road-heat-mask-alpha.png)。

## サブピクセル変位ではどの色空間で補間する？

背景の `ImageData` はsRGB値なので、符号値をbilinear filterで補間する方式と、各サンプルをlinear-lightへ変換してから補間・再符号化する方式を分けた。linear-lightは低コストな8-bit→float LUTとfloat→8-bit LUTを使う。HLSLではsRGB SRVの自動復号とbilinear filterを組み合わせる候補があり、テクスチャ読み込み時の手動変換を省ける（[形式変換の境界](../color/color-management.md)）。

960×540の同じ道路画像、サンプル深度・熱源マスク、時刻1.2秒、変位上限18pxで描画した。linear-light結果を基準にすると、sRGB値バイリニアのMAE/RMSEは0.0110/0.3398、ニアレストは0.0286/0.9702（いずれもRGBの0〜255尺度）。変化した画素はそれぞれ0.977%、1.295%、最大差は39/255、125/255だった。違いは小さい割合の境界画素に集中する。単一の手続き画像で物理的な色補間の優劣が決まるわけではないため、暗部・高コントラスト・実写の背景で確認を続ける。比較画像は [heat-haze-2d の補間比較](https://github.com/lagmajin/heat-haze-2d/blob/main/assets/sampling-comparison.png)。

## 熱源の外を早期に抜ける

熱源値と勾配がどちらもゼロなら変位はゼロなので、背景を直接コピーしてノイズ評価とサンプル補間を省ける。サンプル道路マスクでは960×540画素のうち32,130（6.198%）だけが非ゼロで、残り93.802%がゼロだった。強度8px、linear-light、同じ深度・熱源マスクで、5フレームを暖機し30回描画したヘッドレスChromiumの中央値/p95は、スキップONが16.6/17.9ms、OFFが18.9/22.5ms。両出力の差はRGBAチャンネルで0だった。

同じ計測バッチでsRGB値バイリニアは8.8/10.2ms対17.1/19.0ms、ニアレストは8.5/16.9ms対18.0/20.1ms（ON対OFF）。仮想CPUの負荷で別バッチの中央値は揺れたため、これらはこのブラウザ環境での比較値で、GPU性能を示さない。空間的にまとまった非活性領域が多いときは早期returnが有効な候補だが、GPUでは波面内の分岐発散が増える可能性もある。HLSL上で実測し、低解像度のタイル活性マスクやスキップ無しと比べる必要がある。

## 位相グリッドを細かくすると何が変わる？

PyroLab の CPU 版は位相スクリーンを横4画素の格子で測り、変位を双一次で補間する。これを2画素に変えて、横96・scale 6・haze 1 の同じ炎の画像を比べた。平均絶対差は 0.047 コード、99%点は 1、最大 29 で、2コードを超えた画素は 0.54%。実行時間はシミュレーション込みで 4.14 秒（4画素）と 4.33 秒（2画素）で、差は揺らぎの範囲だった。細い炎の輪郭でも差は小さく、4画素のままで十分だった。

## 合成前にマスクを単独表示する

同じ960×540画面で「合成」「深度」「熱源マスク」を切り替えて、深度と熱源はグレースケールのPNGとして個別に書き出せるようにした。輪郭が曲がった合成結果だけでは、入力画像のcropずれと屈折効果を区別しにくい。各入力を同じ画角で別表示してから合成を見ると、マスク位置の問題を光学パラメータの調整と混同しにくい。これはデバッグ表示であり、最終色や透過を表すものではない。

## 確かめたいこと

- 同じ温度場でも、フレームを進める長さと揺れの周期がずれると印象が変わる。実機の fps に合わせて $\tau$ の係数を調整する必要があるか。
- 背景が暗いほど屈折は見えにくい。煙の濃い場で屈折を残す意味があるかは未検証。
- スクリーン画像のマスクをぼかしてから差分勾配を取ると、境界のレンズ効果とノイズの搬送を独立制御できるか。
- 画面縦位置による奥行き代理と実深度マップで、同じ変位上限を与えたときの前景保護がどう変わるか。
- マスク勾配のゲインと熱源幅を変えたとき、平均差と局所最大差の両方を保ちながら自然さがどう変化するか。
- 同じ構図の実写背景・深度マップで、奥の変位を弱めると前景境界の読みやすさがどの程度改善するか。
- 実写の熱源マスクを使ったとき、8-bit量子化と中央差分の選び方が細い境界の変位をどう変えるか。

## 参考資料

- [WHATWG HTML Standard — ImageDataSettings](https://html.spec.whatwg.org/multipage/imagebitmap-and-animations.html#imagedatasettings) — `ImageData` の `colorSpace` と sRGB 既定値。
- [水滴が通った跡は、なぜ光るのに向こうがよく見える？](wet-trails.md) — 同じ「薄い膜の勾配が背景を曲げる」話。
- [煙のない区間を、輪郭を削らずに飛ばすには？](../transport/ray-bounds.md) — ボリューム側の描画範囲の扱い。
- [PyroLab の実装と差分（private repo、アクセス権限が必要）](https://github.com/lagmajin/PyroLab/commit/6c7b63f126aa2b82c0acf101965b8bcbf7cc7c0) — `volume/render.h` の `refract()`。
- [ビューアの実装（private repo、アクセス権限が必要）](https://github.com/lagmajin/PyroLab/commit/793dea5) — `tools/volume.html` の2パス描画と `tools/test_view.py`。
- [熱揺らぎ 2D/2.5D 画像試作](https://github.com/lagmajin/heat-haze-2d) — マスク、時間変位、画面位置による深度減衰を分けた Canvas 例。
- [production-rendering 計画](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md) — 画質/計算量の比較軸、HLSLとCUDAの移行条件。
- [同じHLSLをD3D12とVulkanで動かすノート](../shading/hlsl-cross-api.md) — DXIL/SPIR-V、記述子、UV向き、最終画像の差分確認。


### 出力解像度と内部field解像度の誤差・評価点数

出力を960×540、1280×720、1920×1080にし、内部noise fieldを全解像度・1/2・1/4で比べた。時刻1.2秒、深度影響65%、lens mix 50%、基準強度8px・尺度28pxとし、「画素固定」と「高さ比で強度・尺度・流れ座標・レンズゲインを拡大」の2条件を分けた。入力背景・8-bit熱源mask・深度画像は960×540からbilinear拡大した。各解像度の全解像度fieldを基準にした画像MAE（RGB 0–255）は次の通り。

| 出力 | パラメータ条件 | 1/2 field: 評価点 / displacement p95 / 画像MAE | 1/4 field: 評価点 / displacement p95 / 画像MAE |
| --- | --- | ---: | ---: |
| 960×540 | 画素固定 | 129,600 / 0.00710 px / 0.000111 | 32,400 / 0.01234 px / 0.000210 |
| 1280×720 | 画素固定 | 230,400 / 0.00608 px / 0.000069 | 57,600 / 0.01059 px / 0.000109 |
| 1920×1080 | 画素固定 | 518,400 / 0.00647 px / 0.000040 | 129,600 / 0.00998 px / 0.000065 |
| 960×540 | 画面比率固定 | 129,600 / 0.00710 px / 0.000111 | 32,400 / 0.01234 px / 0.000210 |
| 1280×720 | 画面比率固定 | 230,400 / 0.00959 px / 0.000119 | 57,600 / 0.01485 px / 0.000190 |
| 1920×1080 | 画面比率固定 | 518,400 / 0.01428 px / 0.000109 | 129,600 / 0.01764 px / 0.000134 |

全解像度解析noiseの有効評価は熱源の非ゼロ画素のみで32,130 / 57,128 / 128,558点。ゆえに全画面1/2 fieldは参照の約4倍評価し、低解像度化だけでは疎maskで計算削減にならない。理想的な熱源ROIに限定した格子は、1/2 fieldで8,814 / 15,450 / 34,875点、1/4で2,280 / 4,028 / 8,814点。ただしROI判定・field書込/読込・dispatchの費用はこの点数に含まない。

960×540の全解像度Python出力は同条件のCanvas PNGと完全一致した（changed pixels=0）。しかし高解像度の元素材はなく、入力をbilinear拡大した単一フレームのCPU画像試験である。高解像度で画素固定条件の誤差がやや小さくなる傾向もこの拡大条件固有。実素材での時間安定性やGPU性能へ一般化しない。低解像度化は画像差、出力画素数、field評価点、ROI/帯域費用を揃えて見て、最終的にHLSL上でGPU timestampを測る。条件を変えた18行のJSON、図、再生成スクリプトは[プロジェクトの研究記録](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#最終出力解像度とfield解像度の比較)および同repoの`assets/output-resolution-study.*`、`experiments/output_resolution_study.py`にある。

## 同じ熱揺らぎパスをDXILとSPIR-Vへコンパイルする

熱源マスク・深度・輪郭勾配・背景を使うスクリーンスペース効果を、GPU上のフルスクリーン三角形1パスとしてHLSLへ移した。CPU側の画像処理と対応づけやすいよう、変位はpixel単位で計算し、最後に幅・高さの逆数を掛けてUVへ変換する。定数は3つの`float4`レーンにまとめ、時間、最大変位、ノイズ幅、深度影響、レンズ混合量を16-byte境界に揃えた。

背景色はsRGB SRVから読み、bilinear filteringで補間し、sRGB RTVへ出す。GPUの形式変換がサンプル時にRGBをlinearizeし、出力時に再encodeする。アルファはsRGB変換されない。CPU側で事前にlinearizeしたデータをこのSRVへ渡すと二重変換になるため、元のsRGB画像データをそのまま格納する。sRGB形式と手動変換の境界は[色管理ノート](../color/color-management.md)を参照。

DXC公式Linux x86_64 release `v1.10.2611` で以下をコンパイルし、4ファイルを生成した：DXIL `vs_6_0`/`ps_6_0`、Vulkan 1.2 SPIR-V `vs_6_0`/`ps_6_0`。Vulkanビルドでは各リソースに明示的な`vk::binding`を付け、フルスクリーン三角形のNDC Y変換もAPIごとに切り替える。bindingはt0背景、t1マスク、t2深度、t3勾配、s0 sampler、b0定数。マスク外で早期returnする枝も含むが、波面内の分岐発散は実機で測っていない。

このLinux作業環境にVulkan ICD、Vulkan GPU runtime、D3D12はなく、コンパイル成功はGPU実行可能性や画像一致の証明ではない。GPU timestamp、最終sRGB画像の比較、枝あり/なしの速度差は未測定。次段階では同じ960×540素材・時刻1.2秒・18px変位でCPU参照とGPU出力を比べ、MAE/RMSE・最大差を取り、複数解像度でwarm-up後のGPU timestamp中央値/p95を測る。SPIR-V descriptor layoutとpresent後の最終画像を検証してから低解像度化やタイル活性判定を加える。


### マスクのタイル粒度と余分な処理面積

熱源maskの非ゼロ画素は32,130/518,400（6.20%）。8-bitマスクで1画素でも非ゼロならタイルをactiveとする規則で4〜64px角をCPU集計した。active tileを個別に処理した場合の対象面積と、active tilesの外接矩形を単一ROIにした場合は次の通り。

| タイル辺 | active tile被覆 | 熱源に対する追加画素 | 外接矩形ROI |
| ---: | ---: | ---: | ---: |
| 4 px | 6.35% | 2.4% | 6.74% |
| 8 px | 6.64% | 7.2% | 7.16% |
| 16 px | 7.04% | 13.5% | 7.41% |
| 32 px | 8.94% | 44.2% | 9.48% |
| 64 px | 10.52% | 69.7% | 11.85% |

細かいタイルは処理画素を疎なmaskに近づけるが、active tile数・dispatch/list管理が増える。粗いタイルは管理対象を減らす一方、空間的な余分処理が増える。単一ROIは道路マスクでは比較的詰まっていても、分離した熱源や穴のある形状では空白を大きく跨ぐためtile listの方が有利になりうる。これはmask形状依存である。

CPU集計であり、HLSL実機上のtile-list生成費、dispatch数、wave divergence、GPU timestampは未測定。出力タイルの範囲と屈折fieldの支持域も同じではない。出力画素を省略する場合はheat maskと輪郭勾配のsupportを覆う。フルサイズ背景をsampleするなら出力範囲を最大変位で膨らませない。背景texture自体をcropするときだけ、crop領域を最大変位とbilinear footprint分拡張し、global clamp規則を保つ。数値のJSON/可視化/再現コードは[heat-haze-2dの研究計画](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#熱源マスクのタイル活性率)と同repoの`assets/mask-tile-*`、`experiments/mask_tile_study.py`。

### active tile listを再利用できるか

960×540、非ゼロ熱源32,130画素、16px active tile被覆36,480画素（7.04%）で画素チェック数のモデルを作った。全画面mask/gradient判定は1フレーム518,400点、active tile listはマスク変更時に一度同じ範囲を走査し、その後は1フレーム36,480点のtile内画素を判定する。効果の重い演算はどちらもper-pixel mask checkの後にのみ行い、実際のsupportを32,130点のまま保つ。2フレーム同じmaskを使うと画素チェックは1,036,800から591,360へ43.0%減となるモデル。maskが毎フレーム変わるケースでは、screen scanにtile内チェックが上乗せされ16〜64px粒度で6〜11%点数が増える。

これは画素数proxyであり、mask/gradient Loadの実費、barrier/atomic、dispatch、cache、wave発散を含まず、速度向上やbreak-evenの保証ではない。固定maskを複数フレーム使うときだけlist再利用を候補とする。全データと式は[プロジェクトノート](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#tile-listを複数フレーム使う条件)、[`tile_cull_amortization_study.py`](https://github.com/lagmajin/heat-haze-2d/blob/main/experiments/tile_cull_amortization_study.py)にある。

### 出力処理ROIとsource texture cropを分ける

出力側のtile/ROIは、出力座標で`heat != 0 OR gradient != 0`のsupportを覆えばよい。フル画像の背景textureを参照する限り、変位先がその出力ROIの外へ出てもsampleできるので、出力処理範囲を最大変位分だけ広げる理由はない。背景texture自体をcropする場合は別で、sample座標を含むよう各軸の最大変位にbilinear filter footprintを足してcropする。

960×540のroad scene、時刻1.2秒、強度8px、noise scale28px、depth weight65%、lens mix50%で試した。support bboxは[403,315,558,540]（exclusive max）。16px tileの出力bboxは[400,304,560,540]（画面7.28%）。strength 8/18/32pxで出力bboxは不変だが、背景cropはbilinear footprint込みで9/19/33px余白へ拡大し、面積は8.41/9.74/11.73%。support外を元画像のままにしtile bbox内だけ変位描画した結果は全画面参照と画素差0。cropしたsourceから同じ範囲をsampleしても3強度×4 tile sizesすべて差0だった。8/16/32/64px tileの全条件と可視化は[heat-haze-2d研究記録](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#出力roiと背景texture-cropの境界安全性)と同repoの`assets/output-roi-safety-study.*`にある。

このCPU試験はsample imageの固定フレームに限る。別のtexture format/gradient filterでもsupportを同じ規則で分類し、画面端でglobal sampler clampを保つこと。

### noise scaleとsource crop余白

16px tile、固定support、時刻1.2秒、depth weight65%、lens mix50%でnoise scale 12/28/50px、strength 8/18/32pxを比較した。観測最大変位成分（各強度行はscale順）は8px強度で5.12/6.70/5.27px、18px強度で11.51/15.08/11.85px、32px強度で20.46/26.82/21.06px。固定フレームで必要なcrop marginを`ceil(max(|dx|,|dy|))+1px`とすると、7/8/7px、13/17/13px、22/28/23px。shaderの宣言strengthを使う保守marginはそれぞれ9/19/33px。いずれのcropでも全画面参照との画像差は0。保守source crop面積は8.41/9.74/11.73%、固定フレームの観測marginではscale順で8.16/8.28/8.16%、8.93/9.47/8.93%、10.15/11.00/10.29%。

観測marginはこのnoise fieldと時刻の結果だけで、アニメーション全体を保証しない。productionでは最大 displacement boundを用いるか、時間domain全体で極値を検証する。noise scaleはsupport boundsを変えず、crop安全余白へ影響するのは実際の変位上限。全9条件は[project report](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#noise-scaleとsource-crop余白)、JSON/グラフ/再現コードは同repoの`assets/source-crop-scale-sweep.*`と`experiments/source_crop_scale_sweep.py`。

### 時間domainでsource cropの余白を調べる

固定フレームの余白はアニメーション全体の最大変位を保証しないため、時刻0〜2秒を60fps（121 samples）で走査した。noise scale 12/28/50pxで最大変位になったsample時刻は0/0.883/0.4秒。強度8/18/32pxの順に、`ceil(max component)+1px`の余白はscale12で9/18/31px、scale28で8/17/29px、scale50で8/15/26px。宣言強度+filter footprintの保守余白9/19/33px。全9条件のピークsample時刻で両cropを照合し、全画面参照との差は0画素。

この走査は60fpsのsampleであり、連続時間の極値証明ではない。時間領域で余白を削る場合は、phaseピークの取りこぼしと補間/時間積分時の間を考慮し、十分な時間oversamplingか解析上界を別途設ける。安全優先の汎用cropはstrength boundを使う。全データ・グラフ・再現コードは[production rendering記録](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#時間domainでのsource-crop余白)、同repoの`assets/source-crop-temporal-sweep.*`と`experiments/source_crop_temporal_sweep.py`。

### tile cullingはmaskの形に依存する

HLSL cull passの規則に合わせ、active supportを`heat != 0 OR central-difference gradient != 0`としてroad、単一円、4 islands、clustered islands、thin waves、dispersed dotsを比較した。支持画素は全形状で画面の6.27〜8.37%に合わせた。16px tile処理面積は順に7.09、7.51、8.59、10.72、19.80、55.94%。1つのbboxで処理すると7.28、9.68、33.58、11.11、80.00、100.00%。離散島や細線ではtile listが単一bboxより処理域を大幅に絞るが、散在dotではtile被覆だけでもsupportの6.68倍となる。道路maskの結果だけで粒度を決められない。

形状に合わせたtile粒度や隣接active tileのregion mergeを候補とし、実GPUではbuild/dispatch overhead込みで見る。小さなtileはoverdrawを減らすがtile数・append metadataを増やす。大きなtileは管理しやすいが点在supportを埋める。このCPU計数はGPUの実測速度を示さない。6形状のmask montage、被覆グラフ、JSON、再現scriptは[project study](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#mask形状によるtile-efficiencyの変化)および`assets/mask-morphology-tile-*`、`experiments/mask_morphology_tile_study.py`。

### 異なるmask形状でもtile ROIの出力差は0か

6種類（road、single disk、four islands、clustered islands、thin waves、dispersed dots）のheat maskを同じ960×540の道路背景へ描画し、全画面参照と16px active-tile ROIを比較した。時刻1.2秒、noise scale28px、depth weight65%、lens mix50%、strength8/18pxの12条件でchanged pixels=0、最大RGB差0。tile判定をheatだけでなく`heat != 0 OR gradient != 0`にすれば、輪郭gradientのみ有効なsupportも保持される。

ここではROI boundsの画像正確性を確認した。tile処理画素数が形状で大きく異なる点は別途考慮し、画像一致から性能向上を推定しない。結果画像、JSON、scriptは[heat-haze-2d](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#異なるmask形状での16px-tile画像一致)の`assets/mask-morphology-roi-render-study.*`と`experiments/mask_morphology_roi_render_study.py`。GPU計測は未実施。

### HLSLでactive tileを圧縮するcompute prepass

16×16 thread groupを出力タイルごとにdispatchし、heat maskまたは勾配が非ゼロのpixelをgroup内で検出、groupshared flagが立ったgroupだけactive tile座標をatomic appendするHLSL compute shaderを試作した。DXC 1.10.2611でDXIL（5,088 bytes）とVulkan 1.2 SPIR-V（2,796 bytes）を生成し、DXIL validatorを通過。shaderとビルド記録は[heat-haze-2d](https://github.com/lagmajin/heat-haze-2d/blob/main/shaders/heat_haze_tile_cull.hlsl)、[`tile-cull-shader-validation.json`](https://github.com/lagmajin/heat-haze-2d/blob/main/assets/tile-cull-shader-validation.json)。

これは構文・コード生成の検証で、GPU dispatch、画像差、速度は未計測。dispatch前に12-byte indirect args bufferを`{0,1,1}`で初期化し、shaderはargs.xをcounterとしてatomic incrementする。最大group数分のappend listを確保し、cull後はUAV書込からindirect/readへのbarrierを行う。atomic listの順序は不定。mask/gradientの読み取り、group barrier、atomic、後続のlist-driven passが増えるので、静的カバレッジが小さくてもpixel early-returnより遅い可能性がある。実GPUでは前処理を含む総GPU timestampと最終画像差を、全画面pixel分岐・active flag参照・圧縮list方式で同一条件比較する。

### tile listで出力を省くときのbackground copy費

active tile以外の出力pixelを省略するcompute passは、元背景をoutputへ先にcopyしていないと未処理領域が古い/未定義値になる。そこでcopy+cull+tile composite構成をHLSLで試作し、copy、tile cull、active tile consumerの3 compute shaderをDXILとVulkan 1.2 SPIR-Vへコンパイル、DXIL validatorを通した。実行順はindirect args `{0,1,1}`初期化→cull（x countをatomic増分）→UAV/indirect barrier→source copy→tile composite indirect dispatch。compositeはsRGB SRVからlinear sampleしsRGB encode後にUNORM UAVへ格納する。shaderとサイズ/hashは[heat-haze-2d](https://github.com/lagmajin/heat-haze-2d/tree/main/shaders)の`heat_haze_copy.hlsl`、`heat_haze_tile_cull.hlsl`、`heat_haze_tile_composite.hlsl`、`assets/tiled-hlsl-pipeline-validation.json`。

format payloadだけの計数では、fullscreen passがscreen pixelごとにheat1B + gradient8B + source4B + output4B、support pixelにdepth1Bを追加。tile方式はmask-change時のcull 9B/pixelと12B/active tile、毎frameのsource→output copy 8B/pixel、tile判定とactive shadingを加算した。16px tileのtile/fullscreen nominal payload比はmask1回使用でroad1.067、thin waves1.136、dispersed dots1.335。maskを2回使うと0.803/0.872/1.071、4回では0.671/0.740/0.939。仮定と全条件は[project report](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#fullscreen早期returnとtile-pipelineの名目payload比較)、`assets/tiled-gpu-access-model.*`、`experiments/tiled_gpu_access_model.py`。

このnominal payloadはGPU memory trafficや速度の実測ではない。bilinear cache/taps、barrier、copy engine overlap、occupancyや命令費を含まない。また3 shaderはcompile onlyで、UAV format supportやdescriptor/barrier setup、出力画像一致も未検証。dynamic backgroundならfull copyは毎frame必要。GPUでpixel early-return pathとcopy+cull+tile pathのend-to-end timestampを同条件測定して採否を判断する。

### compute compositeでsRGB encodeする方法

copy passはR8G8B8A8_UNORM SRVから同形式UNORM UAVへ値を写す想定。256の全8-bit code valueはfloat round-trip後も差0。compositeはsRGB SRVでlinear filteringしてから、UNORM UAVへ書くためshaderでanalytic sRGB encodeする。この式を既存Canvas参照の4097-entry output LUTと比べた。6 mask×強度8/18pxの12条件で最大差1/255、変化pixel率0.145〜0.886%、RGB MAEは0.000548〜0.003525/255（最大はroad、18px強度）。これはLUTのlinear-input量子化による丸め差で、GPU実機の差分ではない。

GPUのsRGB SRV filter精度、`pow`実装、UNORM UAV roundingは未実測。厳密なpixel parityが必要なら4097-entry LUT encode案も比較し、3 lookup/画素の追加費用をtimestampで見る。画像と全数値、再現コードは[project study](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#srgb-srvとanalytic-encodeの画像差)、`assets/tile-color-encode-*`、`experiments/tile_color_encode_parity_study.py`。

### 疎な熱源を矩形・タイルで限定する案

`heat-haze-2d`のsample-road-heat-mask.png（960×540、8-bit grayscale）を解析すると、マスク非ゼロは32,130画素（6.198%）。マスク値または中央差分勾配が非ゼロの外接矩形はx=403..557、y=315..539の155×225画素で、全画面の6.727%だった。画素単位の式評価をこの矩形に限れれば93.27%分の画素は省ける形状だが、測定した実行時間ではない。出力supportはheatまたはgradientが有効な画素を覆う。背景textureをフルサイズで保持するなら、変位先がROI外でもそのままsampleできるためoutput ROIを膨らませない。source textureをcropする場合にだけ変位上限とfilter footprint分を追加する。

画像ROIと全画面の出力差、CPU時間は今回のLinux環境でブラウザーが利用できず測定できなかった。GPUでは画素分岐に加え、マスク活性のタイル判定で波面内の分岐発散を減らす案がある。タイルの誤差/余分に処理する面積、マスク帯域、GPU timestampを比較してから採用を決める。数値の条件と同じ説明をheat-haze-2dのproduction-rendering計画にも記録した。

### 半解像度ノイズ場の時間誤差と疎ROIの計算量

2×2低解像度レンダーターゲットの画素中心（元画像の整数index座標では0.5, 2.5, …）でノイズを評価し、最終合成時にバイリニア補間する方法を調べた。960×540、同じ道路背景・画像マスク・深度、強度8px、スケール28px、深度影響65%、lens mix 50%、60fps相当で効果時刻0〜2秒（121フレーム）。マスク画像を入力したため熱源幅スライダーは不使用。熱源のある画素・全時刻のノイズ変位差は平均0.00226px、p95=0.00678px、p99=0.00955px、最大0.04473px。熱源と勾配を持つ境界ではp95=0.00700px、最大0.04473px。60fpsの隣接時刻で候補が加える変位差の変化はp95=0.000106px、最大0.000348px。

時刻1.2秒の最終画像差は144画素（0.0278%）、RGB MAE=0.000111/255、RMSE=0.01131/255、最大3/255だった。Pythonの全解像度参照はChromiumの実レンダーと一致し、解析式を0画素差で照合した。PNG/JSONと再現コードは[プロジェクトの計画書](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md)、[`noise_temporal_study.py`](https://github.com/lagmajin/heat-haze-2d/blob/main/experiments/noise_temporal_study.py)および同リポジトリの`assets/half-res-noise-*`にある。

全画面半解像度場は129,600点/フレームで、参照Canvasの非ゼロ熱源32,130画素の4.03倍。疎マスクでは全画面パスが計算を増やす。活性ROIとバイリニア隣接テクセルを含む最小半解像度格子なら8,927点で、理想計数上は72.2%少ない。ROI限定のパス起動・field帯域・GPU時間は未測定。画質の小さい差を確認できたのはこの道路素材と条件に限り、追加パス込みの実GPU性能は不明。

## Canvasの固定時刻を比較する

アニメーションの `requestAnimationFrame` に渡される時刻を描画関数へ明示的に渡すと、固定した経過時刻で同じフレームを再現できる。CPU比較ではアニメーションを一時停止し、同じ時刻で5フレーム暖機した後に30回同期描画し、各呼び出し内だけを`performance.now()`で計測する。描画間にはイベントループへyieldしてUIを更新するが、待ち時間は計測区間へ含めない。ON/OFF出力を`ImageData`で読み、差分も同時に確認する。

960×540、時刻1.2秒、強度8px、スケール28px、速度42/100、熱源幅30%、深度影響65%、輪郭混合50%、手続き背景・マスク、HeadlessChrome 156/Linux x86_64で5暖機・30回測った。linear-light/sRGB/nearestのスキップON中央値は11.9/8.5/8.5ms、OFFは17.0/15.7/15.5ms。p95はそれぞれON 17.1/11.7/10.9ms、OFF 19.2/19.1/17.3ms。3方式とも出力差は0画素だった。

この値は同期Canvas処理時間で、requestAnimationFrameの待ちや画面提示、GPU計測を含まない。連続測定でもホスト負荷やJITで結果が揺れるため、個別環境の反復値として扱う。方式ごとに色補間も変わるので時間だけで品質を決めず、別の補間画質比較と併記する。

## 輪郭レンズ項の勾配正規化を条件付きで簡約する

レンズ変位の参照式を $\mathbf{g}/|\mathbf{g}|\cdot\operatorname{saturate}(|\mathbf{g}|k)$ とすると、$|\mathbf{g}|k\le1$ の範囲では $\mathbf{g}k$ と等しい。小さい勾配は二乗長を閾値と比較して直接乗算し、大きい勾配だけ逆平方根を使えば、勾配長のsqrtと2つの成分除算を省ける。元と同じく$|g|\le10^{-8}$はゼロとする。HLSLの既定パスに簡約式を置き、`HEAT_HAZE_REFERENCE_LENS`で元式へ戻せるようにした。

960×540の8-bit sample-road-heat-mask.png、中央差分、gain=36では、熱源または勾配が有効な32,673画素のうち314（0.961%）が大勾配fallbackに入る。numpy float32の2式間最大ベクトル成分差は`5.96e-8`。変位上限18px、lens mix 100%でも変位差は約`1.1e-6px`。DXC v1.10.2611、`-O3`のDXILで参照版は勾配部分にsqrtと2成分除算、簡約版は二乗長比較・分岐とfallbackのrsqrtになった。DXILファイルは6128Bから6216Bへ88B増加した。これは演算列とコードサイズの観察で、実GPU速度の改善を示さない。勾配境界での分岐発散をGPU上で測っていないため、採用にはA/B timestampと最終画像比較が必要。

### ノイズ場の解像度・尺度・強度を振る

最終画面960×540を保ち、内部ノイズfieldを全解像度、1/2、1/3、1/4、尺度を12/28/50px、変位強度を8/18pxに組み合わせて時刻1.2秒の24条件を比較した。入力は同じ手続き道路背景、8-bit熱源マスク、深度画像、深度影響65%、lens mix 50%、linear-light補間。尺度12px・強度18pxの1/4 fieldでも、熱源support上の変位誤差p95は0.0687px、最終画像MAEは0.000952/255、最大差11/255。尺度28px・強度8pxでは1/2 fieldの誤差p95=0.00710px、画像MAE=0.000111/255、最大3/255。1/4 fieldではそれぞれ0.01234px、0.000210/255、最大4/255だった。

熱源マスクは32,130有効画素。全画面fieldなら1/2=129,600、1/3=57,600、1/4=32,400評価点なので、最初の2段階は疎なmask上の解析noiseより評価が多い。field ROIとバイリニア隣接を含む矩形格子は各2,280〜8,814点となり候補だが、GPUのpass/texture overheadは含まない。全条件JSONとPNGは[`heat-haze-2d`の sweep artifacts](https://github.com/lagmajin/heat-haze-2d/tree/main/assets)、計算コードは同repoの`experiments/noise_resolution_quality_sweep.py`。評価したのはfield解像度で、最終canvasサイズやGPU時間は未検証。

### HLSL タイル寸法のコンパイル比較

active tile cullとcompositeの両方で`HEAT_TILE_EDGE`をcompile-time defineにし、8・16・32pxの正方タイルをDXC 1.10.2611で生成した。各寸法についてDXILとVulkan 1.2 SPIR-Vを作り、DXIL 6本はvalidatorを通過した。cullのDXILサイズは5,084/5,088/5,096 byte、compositeは6,784/6,796/6,800 byte。SPIR-Vはcullが全て2,796 byte、compositeが全て6,416 byteだった。hashと再現用コマンドは[heat-haze-2dのvariant JSON](https://github.com/lagmajin/heat-haze-2d/blob/main/assets/tile-edge-shader-variants.json)と同リポジトリの`docs/production-rendering.md`に記録した。

このコードサイズ差からGPU速度は推定できない。32×32は1 group 1,024 threadでD3Dの上限に達し、Vulkan実装の制限、占有率、register pressureを実機で確認する必要がある。大タイルはlist/dispatch件数を抑え得る一方、細波や散在点の余分な被覆を増やす。小タイルは被覆を絞りやすいがgroup・atomic・list trafficが増える。tile寸法が変わればactive coverageも変化するので、同寸法のcull/compositeを使い、画像一致とcull込みtimestampをGPUで測って選ぶ。今回の結果はコンパイル可否・バイナリサイズのみで、実行・画質差・速度の比較は未実施。

### タイル寸法を変えた名目転送payloadの形状差

960×540の6種maskについて既存のheat/gradient supportとactive tile coverageを再利用し、8/16/32px tileのcopy+cull+compositeモデルを組んだ。fullscreen baselineは`17*N+support` bytes、mask更新時のcullは`9*N+12*activeTiles`、各frameはbackground copy `8*N` + tile coverage `9*coverage` + support処理`9*support`とし、list再利用K回の平均比を計算した。K=4ではdispersed dotsが8/16/32pxで0.774/0.939/1.118、thin wavesが0.704/0.740/0.814、roadは0.670/0.671/0.681。小tileは細く分散したshapeのoverdrawを抑えるが、active tile数とlist/dispatchコストが増えるため、roadのような連続形状では差が小さい。条件別の再生成コードとJSON/図は[プロジェクトの記録](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#81632-px-tile-edge-nominal-payload-model)にある。

これは形式サイズからの名目payload式で、DRAM traffic・bandwidth・GPU時間ではない。cache、barrier/dispatch、occupancy、copy overlapを除いているため、速度判断には使えない。実機の画像差と全パスtimestampを同条件で測る必要がある。

### Tile dispatch端数とactive list容量

幅・高さを各1〜129、edgeを8/16/32pxとし、四隅と中央にsupport点を置いて幾何条件をCPUで確認した。同一edge、dispatch group数を`ceil(width/edge) × ceil(height/edge)`、active list capacityを全group数以上にすれば49,923組すべてsupportを覆った。一方、cull/composite edgeを不一致にした18組はすべて境界supportを失う例が出た。17×17画像でcull=8px、composite=16pxなら最後の点を覆えない。数値一覧と再生成コードは[プロジェクトの研究記録](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#tile-dispatch-tail-pixels-and-list-capacity-contract)にある。

実装契約はlist容量を`ceil(W/edge)*ceil(H/edge)`個の`uint2`以上とし、dispatchはceil-divide、shaderは画面外threadをbounds check、indirect args 12 bytesを`{0,1,1}`へ事前初期化する。cull/compositeは同じedge・出力寸法でビルド/実行し、寸法変更時はlistを作り直す。この検証は座標幾何のCPU modelで、HLSL atomic、API barrier、resource layoutやindirect実行を検査していない。

### 深度減衰weightの画質と計算量

960×540 road sceneで強度18px、noise scale28px、時刻1.2秒、lens mix50%を固定し、depth weight 0/35/65/100%とdepth texture/screen-Y fallbackを比較した。weight 65%でsupport上の変位平均は3.624から3.167px、p95は10.414から9.822pxへ下がる一方、最大値は15.012から14.987pxとほぼ不変。depth texture/65%の画像は0%に対し11,668 pixels（2.251%）が変わり、RGB MAE 0.0468 code/255、最大差130 code。輪郭gradientを正規化するlens変位が一部で減衰を相殺するため、最大値だけでは見た目の変化を捉えにくい。8枚のレンダーと数値/コードは[heat-haze-2dの成果物](https://github.com/lagmajin/heat-haze-2d/tree/main/assets)および同repoの`experiments/depth_weight_render_study.py`。

ここでのdepthは実測3Dではないgrayscale guidance map。depth weightは熱sourceと勾配の値を変えるが、supportの有無によるshader early return前の活性画素を減らさないため、単独でpixel処理量は削らない。比較値はCPU float32 modelで、GPU時間・知覚評価ではない。

### noiseとcontour lensを分けた画像シート

同一のroad scene、960×540、t=1.2s、strength18px、scale28px、depth weight65%、lens gain36で元画像/noise-only/contour-lens-only/50:50合成をレンダーし、さらにweight 0%/65%も6画像シートにまとめた。support上の平均変位はnoise-only 2.070px、lens-only 5.484px、混合3.167px。視覚比較とpixel/motion数値は[heat-haze-2dのrender sheet](https://github.com/lagmajin/heat-haze-2d/blob/main/assets/heat-haze-component-render-sheet.png)、JSONと再生成scriptにある。同じ時刻の可視化であり、自然さの主観評価やGPU速度は測っていない。

深度weight sweepのnoise場は未減衰場へ深度付きmaskを一度だけ適用するよう統一した。修正版のdepth texture/65%ではsupport平均変位3.167px、p95=9.822px。weight 0から画像が変わる画素は11,668（2.251%）、MAE=0.0468 code/255、最大差130 code。最大変位は15.012から14.987pxへわずかに変化する。lens direction normalizationが局所ピークを保つので平均/percentileと画像を見る必要がある。

### 熱源勾配textureを圧縮または都度計算する

R8 maskから中央差分したRG32Fを基準に、RG16F、RG8_SNORM、4近傍R8 maskからの直接差分をroad等6形状×強度8/18pxで比較した。RG16Fはgradient格納を8から4 B/pixelにし、36条件全体で変位誤差最大0.0024px、画像最大差1/255、最大MAE=0.0000135 code。RG8_SNORMは2 B/pixelだが、road/18pxでは変位p95=1.232px、最大1.591px、画像最大差158/255。8-bit mask由来の小gradientがsnorm量子化で消える。直接計算は4近傍mask差分を使い、CPU上36条件すべてRG32Fと画素一致したが、4 extra R8 load/pixelとなる。全条件・図・再生成scriptは[heat-haze-2dのgradient study](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#熱源gradientの格納精度と読み出し案)を参照。

HLSL cull/compositeに`HEAT_HAZE_DERIVE_GRADIENT=1`を追加しDXIL/SPIR-V compileとDXIL validationを確認。直接案は名目上4 B/pixel neighbor loadで8 B RG32F fetchを置き換え得るが、cache・load issue、両passでの再計算、precompute costを含めていない。RG16Fは画質の安全候補、直接算出は実機測定候補、RG8_SNORMは現条件で不採用候補。GPUのformat supportとend-to-end timestampは未測定。

### gradient fieldを毎frame読むかmaskから計算するか

gradient build（中央差分用に5 logical mask byte load/pixel+field write）、cull scan、active-tile composite内のmask/gradient判定を合算するnominal payload modelを、6 mask×8/16/32px×K=1/2/4/8/16/60 frame reuseで作った。road/16px/K=4はRG32F/RG16F/RG8_SNORM/direct R8が3.18/2.00/1.41/0.83 MB/frame、thin waves/16px/K=16は1.64/0.97/0.63/0.68 MB/frame。direct差分はgradient field生成なし、center heatと4隣接mask load。詳細JSONと再生成scriptは[heat-haze-2dのproduction rendering記録](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#gradient-storageの再利用損益モデル)。

名目byte式ではdirectが多くの条件で低く、mask reuseとactive coverageが大きくなるとRG8_SNORMの小さいfetch footprintが一部条件で低くなる。しかしRG8_SNORMは前のquality studyで変位/画素誤差が高く、payloadだけでは採用できない。RG16Fとdirect R8はtexture issue、ALU、cache等が異なり、実機時間で決める。数値は形式/load payload算術で、DRAMやGPU実時間を表さず、GPU format support・実HLSL画質一致・timestampは未検証。

### direct-gradientのDXIL命令callsite

DXC 1.10.2611 `-O3`のstatic DXIL callsite数で、precomputed→directのtexture Loadはcull 2→5、composite 3→6。compositeはdepth mapのloadを含み、差分はgradient texture read 1つを隣接mask 4 loadへ置換したもの。SampleLevelとTextureStoreは各1のまま、cull AtomicBinOpは1、group barrierは2で両方式共通。DXIL binaryはcull 5,088→5,040B、composite 6,796→6,736Bだが、サイズ減はruntime load減を意味しない。個別callsiteと再生成scriptは[heat-haze-2dの記録](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#direct-gradient-dxil-static-callsites)。

これは最適化後DXIL内の静的callsite数で、分岐・bounds・active maskによる実行回数、cache、hardware lowering、occupancyや時間は測っていない。direct pathは8-byte gradient fetchを4つの1-byte隣接mask fetchへ替える候補で、texture issue数やaddress計算が増える。GPUのtimestamp/counterで確認するまで性能結論は出せない。

### 8-bit gradientをゼロ中心でpackしても残る量子化誤差

RG8_SNORMは[-1,1]の広い範囲に8bitを使い、実際の中央差分gradientが[-0.5,0.5]のため、R8_UNORM decode案も比較した。単純`encode=g+0.5 / decode=code-0.5`はcode128を0.00196へdecodeしてゼロ場にbiasが入り、画像MAE最大0.631 codeとなった。zero-centered方式`q=clamp(round(g*255)+128,0,255)` / `decode=(q-128)/255`なら0は厳密保持し、RG8_SNORMより誤差が下がるが、6 mask×2 strength全36条件で変位誤差最大0.797px、画像差最大MAE 0.02744 code、changed pixel率最大1.832%、最大差94/255。RG16Fは最大変位差0.0024px・画像最大1 codeで精度が大幅に良い。測定条件と再生成コードは[gradient storage study](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#rg8_unorm-gradientをゼロ中心で量子化する)。

HLSLにR8G8_UNORMを`sample-128/255`でdecodeするmacro variantを追加し、DXIL/SPIR-VとDXIL validatorを確認した。zero-centered8bitは圧縮案としては改善したが高contrast sceneの局所差が残る。GPU format support/出力/速度は未計測なので、現時点ではRG16FまたはR8 maskからの厳密差分を優先評価する。

### group shared memoryにhalo付きmask tileを置く

各compute groupで1px halo付き`(edge+2)²` heat値をshared stagingし、各threadが中央差分gradientを4近傍から求めるHLSL pathをcullとcompositeへ実装した。8/16/32px edge、寸法1〜129から選んだ17×17組の867条件はCPU referenceとexact一致し、960×540の6 maskも3 edgeで一致。DXC 1.10.2611で3 edge×2 passのDXIL/SPIR-VをcompileしDXIL validation通過。再現code・数値・hashは[projectのshared gradient study](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#shared-memory-haloからgradientを計算する)。

論理R8 global loadsはdirect 5-load方式比でcullがedge8/16/32で31.5/25.5/22.7%、compositeはshape依存で約22.5〜31.8%。代償はgroupあたりshared float 400/1,296/4,624B、cull barrier 2→3、composite 0→1。これはDRAM trafficでもGPU時間でもない。shared read、barrier、load loop、occupancy、direct pathのcache hitを省いた式なので、実機timestampとcounterで確認が必要。

### cullではgradient値よりゼロ判定だけを計算する

active tile cullが必要とするのはgradient値でなく`gradient != 0`。R8 UNORM maskの中央差分はゼロ iff `right == left && down == up`なので、shared mask tileから隣り合う2組を直接比較するpredicateに置き換えられる。867寸法/edge CPU条件と6実験mask×8/16/32 edgeでgradient supportの一致を確認。DXIL edge16静的IRは`fsub` 2→0、`fmul` 2→0、`fcmp` 3→3、textureLoad callsite 1→1、code size 5,360→5,340 byte。detailと再生成scriptは[shared-gradient-tile study](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#cullでgradientを算出せずsupportだけ判定する)。

これは同一8-bit mask値を比較する静的コンパイラ出力。GPU速度/occupancyは未測定で、ALU削減が実時間へ反映されるかは実機timestampで確認する。

実GPU測定向けにfull-screen対copy+cull+indirect compositeをpass別/end-to-end GPU timestampで比較するprotocolとCSV analyzerを追加した。adapter/driver/API、固定条件、warmup、randomized paired blocks、median/p95、bootstrap CI、image parityを記録する。現workspaceにはphysical GPU、`/dev/dri`、Vulkan ICD/D3D12 runtimeがないため、timing CSVや性能結論はまだない。[protocol](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/gpu-benchmark-protocol.md)

上昇流profileをraw heat weight、smoothstep heat、mask内uniformで比較。smoothstepはroad displacement/frameDelta error p95が0.043/0.0028pxだが、edge displacement spatial gradient p95 0.490→0.491pxで境界平滑化効果なし、DXIL/SPIR-V binaryも32/112B増加。二値maskではprofile変更が効かない。現状raw profileを保つ負の結果。[renderと数値](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#heatに応じた上昇流速度profile)

## ROI矩形かtile cullingか

GPU移植で疎な効果maskを処理する場合、supportの外接矩形ROIとtile listのどちらを使うかはmask形状と更新頻度で決まる。`heat-haze-2d`の960×540名目payloadモデルでは、道路・円・密集島maskのROIはfull-screen比53.8〜67.5%で、tile listを作るscan費を回収するにはroadの例で8px tileですら約8,799 frameのmask再利用が必要だった。一方、細長いwaves (ROI 90.1%) や散在dots (ROI 101.4%) はbbox内の空白が大きく、小tile cullingが約1.4〜2.6回の再利用でROIを下回る条件がある。32px tileではdotsのcoverage増加により損益分岐が約19.5回へ後退した。

これはmask support boundsが既知かつキャッシュ済みのときのresource-format byte計数であり、bbox構築、GPU timestamp、DRAM挙動を含まない。dynamic ROI boundsをGPUからCPUへreadbackする設計は同期費用が別途発生し得る。固定maskならROI、散在形状かつ長い再利用なら8/16px tileをまず候補とし、実機では同じ出力条件の画像差とend-to-end timestampで選ぶ。詳細と再生成可能なJSON/PNG/Pythonは[実験リポジトリ](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#境界矩形roiとtile-cullingの選択)。

## Active tile list の座標をどう格納する？

現行のHLSL cull passはactive tileごとに`uint2(x,y)`をatomic appendする。960×540の最大容量確保では、8/16/32px tileの常駐listは65,284/16,324/4,084 bytesになる。row-majorの線形indexを1個のuintでappendすれば座標2成分はconsumer側で割り算・剰余から復元でき、容量は32,644/8,164/2,044 bytesと半分になる。dense bitsetは1 tileあたり1 bitで1,020/255/64 bytesだが、bitset単体にはactive tile数も圧縮dispatch listもない。consumerはfull tile gridをlaunchしてbit検査するか、scan/compactionの追加passを行う必要がある。

これは最大容量とmetadataサイズの算術で、atomic競合、consumerの座標復元命令、bitset書込/検査、pass起動、barrier、GPU時間を含まない。形状ごとにactive tile数は変わるが、安全な最大list容量は全grid tile数で決まる。GPU timestamp環境が得られたら、現在のuint2版に対してlinear indexを最初の低リスク比較とし、bitsetはfull-grid bit-check案と別compact pass案を分けてend-to-endで測る。[図・JSON・再生成script](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#active-tile-metadata-encodings)。

## 低解像度maskで勾配を取る順番

960×540のroadと5つの診断用maskについて、heat maskを1/2・1/4・1/8へbilinear縮小した。輪郭勾配は (A) 縮小heat上で中央差分し、縮小格子間隔で割って出力pixel単位へ戻す方法と、(B) 元解像度で勾配を計算してheatとgradientを別々に縮小する方法を比較した。両方をbilinearで出力寸法へ再構成し、同じbackground/depth/時刻/変位上限でレンダーを比較した。

道路maskは1/8でも熱源の0.5 threshold輪郭IoU 0.994、最大境界距離2px、RGB MAEはfull-resolution比0.0212/255 (A)、0.0188/255 (B)。幅7pxのthin wavesは1/4でIoU 0.849・最大距離2px、1/8でIoU 0.550・最大距離7.21pxに低下し、最終画像MAEは1/8で0.967/0.561 code/255となった。広く滑らかなroad maskの縮小精度を、細線や点群へ一般化できない。勾配を縮小格子で再計算するときは、格子間隔で割って出力pixel単位へ換算する。Bの画像MAEはこの固定条件の多くで小さかったが、変位p95の優位性はscale/maskで一貫しなかったため、採用方式を一律に決められない。

これはfloat32 CPU画像試験で、GPU texture filtering、R8再量子化、timestampは未検証。gradient fieldを1/4幅・高さにするなら名目field容量は16分の1だが、実時間削減は追加passとfilter込みで測る必要がある。[比較と再生成script](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#低解像度maskで勾配を計算する順序)。

## 動くheat maskを縮小fieldで追う

road、thin waves、dispersed dotsを960×540でx=18px/s・y=5px/s、60fps、0.5秒/31 frame移動させた。これは1 frameあたり0.30/0.083 pixelのサブピクセル移動である。full-resolution moving maskを参照に、1/2・1/4・1/8縮小textureの再構成を比較した。縮小heat上で動かしてから勾配を取る方法と、source-resolution gradientをheatとは別に縮小してから動かす方法を比べた。同じnoise time、depth、strength 8px、noise scale 28pxを使った。

roadのderive-before-reduce/1⁄8は各frame内のpixel変位誤差p95をframe間でもp95集計すると0.269px、隣接frameの変位増分残差p95は0.091px、中央frameのRGB MAE=0.0054/255だった。thin wavesの同指標は1⁄2でも4.03/3.99px、1⁄8では7.93/4.00pxとなった。dispersed dotsの1⁄8は6.90/4.03px。広いroad heatでよい縮小結果でも、細線・点群の時間変化には転用できない。勾配を先に縮小する案は中央frameのimage MAEを下げる場合が多かったが、変位p95の一貫した優位はなかった。

ここでのtemporal increment residualは各frame間のcandidate変位差からfull-resolution参照の変位差を引いた値で、主観的ちらつきやGPU時間ではない。3つの合成/road mask、1背景・深度のCPU float32モデルで、縮小後のR8再量子化も未実施。実機採用前に動画素材で視覚評価し、HLSLの出力差とend-to-end timestampを測る。[画像・JSON・再生成script](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#動くmaskの低解像度fieldで時間誤差を測る)。

## 縮小heat textureのR8保存誤差

動くmask比較に縮小heatの保存形式を追加した。reduced base heatをfloat32のまま使う条件と、nearest 8-bit codeへ一度丸めてR8 UNORM保存する条件を対にし、bilinear translation/filter後はfloatとして扱った。3種類mask×3縮小率×2勾配順の31 frame比較で、R8の最大追加変位p95差はroad/1⁄2で0.0133px、temporal increment p95差0.000644px、中央画像MAE差0.000222/255だった。thin wavesとdispersed dotsはほぼ差なしで、こちらの二maskはおもに0/1値。縮小率やsupport形状の誤差はR8量子化差より大きかった。

これは縮小heat maskの保存精度のみで、gradient textureのRG8量子化とは別の比較。毎frame R8書き込み、mipmap、GPU sampler精度、runtimeは未検証。単純な0/1中心maskならR8保存で目立つ追加誤差は予想されにくいが、smooth grayscale tailでは別途実素材で確認する。[paired deltaと再生成script](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#縮小heat-textureのr8-unorm量子化影響)。

## HLSL active tile listをlinear uintへ圧縮する

active tile listの既定`uint2(x,y)`を、row-major linear index `y*ceil(width/tileEdge)+x`で保持する compile variantをcullとcompositeの両HLSL passに実装した。consumerはlinear indexを`% tileColumns`と`/ tileColumns`で座標へ戻す。960×540のworst-case list allocationは8/16/32px edgeで65,280/16,320/4,080 bytesから32,640/8,160/2,040 bytesへ半減する。

DXC 1.10.2611でDXIL compile+validatorとVulkan 1.2 SPIR-V compileを実行した。binary size差（linear−uint2）はDXIL cull -8/-20/-12 B、composite -40/-52/-56 B、SPIR-V cull +80/+80/+80 B、composite +112/+112/+112 B（8/16/32px順）。SPIR-V側の増加はconsumerの除算/剰余など座標復元コードを含む。binary byte差から実行速度は予測できない。低いbuffer footprintと引き換えに、composite groupごとのinteger quotient/remainderを加えるため、選択はGPU timestampとmemory pressureを実機で測るまで保留する。

API側で両passに`HEAT_TILE_LIST_LINEAR_INDEX=1`を揃え、structured buffer strideを4 bytesにする必要がある。既定uint2 variantは8-byte strideのまま。GPU device実行、resource binding、image parity、性能は未検証。[compile report/chart/script](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#active-tile-metadata-encodings)、HLSLは[active tile cull](https://github.com/lagmajin/heat-haze-2d/blob/main/shaders/heat_haze_tile_cull.hlsl)と[composite](https://github.com/lagmajin/heat-haze-2d/blob/main/shaders/heat_haze_tile_composite.hlsl)。

## Heat mask境界をblurするとtile workはどう変わる？

R8 heat maskへGaussian sigma 0/0.5/1/2pxのpre-filterを行い、同じroad背景・深度・時刻1.2s・変位18pxで最終画像と熱源supportを比較した。tile活性はheatまたはgradient componentが1/255 codeを越えるpixelを含む8/16/32px tileとして数えた。road maskはsigma=2pxでRGB MAE=0.0168/255、edge-band mask curvature p95が0.00784から0.00173へ減り、16px active tileは137から142へ小幅増。対してthin wavesのsigma=1pxはcurvature p95を2.0から0.218へ減らすが、supportは6.67%から9.92%、16px active tileは401から467へ増え、画像MAEは0.3875/255。散在dotsはsigma=1pxでsupport 8.37%から15.62%、tile 1,141から1,300へ増加。sigma=2pxではsupport 25.76%・tiles 1,496。

blurはcontourを柔らかくする画質調整としては使えるが、細線や点群では温度supportを広げてtile workを増やす。静止maskならblur生成を事前計算できるが、動的maskではconvolutionと更新頻度を計上する。これはthreshold 1/255を使ったstatic CPU geometry/image modelで、subjective qualityやGPU時間を測っていない。詳しい画像/JSON/scriptは[production rendering study](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#mask-blurが輪郭とtile活性に与える影響)。

## 動くmaskのedge blurとtile処理面積

Gaussian preblurしたroad・thin waves・dispersed dotsを60fps/0.5秒/31 frame、0.30/0.083 px per frameで移動した。blur maskの隣接frame displacement incrementからunblurred基準のincrementを引いた残差p95はroad σ=2pxで0.0876px、細波σ=2pxで3.55px、dots σ=2pxで3.41pxだった。これは基準との差分であって知覚flicker値ではない。

各frameの1-code supportと16px active tileを時間平均すると、roadはσ=0のsupport 6.11% / 146.7 tilesからσ=2の5.84% / 139.6 tilesへ減った。一方thin wavesは7.46% / 416から14.05% / 549（約32%増）、dispersed dotsは10.07% / 1,131から26.34% / 1,509（約33%増）。細線・点群はblurで温度裾が広がり、面積処理も増える。single static frameより、maskのmotionとcull thresholdを含むtime averageがpipeline cost計画に近い情報になる。

これはstatic preblurを先に生成するCPU modelで、dynamic blurのconvolution費用、GPU timestamps、主観的ちらつき試験は未実施。詳しいPNG/JSON/scriptは[実験記録](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#動くmaskのedge-blurと時間誤差)。

## 温度場から光路差への薄層モデル

熱揺らぎのscreen-space displacementを物理量へつなぐ最小モデルとして、一定圧力の理想気体で密度が `1/T` に比例し、Gladstone–Dale関係で屈折率の `n-1` が密度に比例すると置く。背景空気との差分 `n(T)-n_ambient` を奥行き `z` に沿って積分したOPLを作り、小角・直線光路の薄層近似で `alpha ~= grad_perp(OPL)`、画素変位を `f_px*(1-z_layer/z_background)*alpha` とする。つまり温度は屈折率差を通じて光路差へ入り、その横勾配がray bendを作る。screen-space heat mask式を物理モデルへ拡張するときの基準関係になる。

合成Gaussian plumeのCPU試験では300K ambient、最大+80K、5m path、960×540を使い、256 depth samplesを数値参照とした。1/2/4/8 sampleで変位p95誤差は0.00992/0.00229/0.000562/0.000140px、中央道路画像のMAEは0.00100/0.000247/0.000071/0.000019 /255だった。奥行き変化が滑らかなこのprofileなら少数sampleで十分近いが、256点は厳密な連続積分ではなく、この結果を急峻な層や乱流へ一般化できない。

制約はfirst-order straight-ray thin screenであり、ray path feedback、乱流、熱輸送、波長分散、実カメラ校正は含まない。sample count×pixel数は名目field evaluation量にすぎず、GPU timestamp、帯域、shader性能は未計測。したがってHLSLではCPU基準に対する画像・変位誤差と実GPU時間を別々に検証する。画像・JSON・再現scriptと式/条件は[`heat-haze-2d` study](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#温度から屈折へ薄層光路積分の基準)に記録した。

## 可視光の屈折率分散とレイ曲がり

温度起因のheat hazeに色ずれを入れる価値と、screen-spaceの一段変位が外れる条件を調べた。空気屈折率を `n-1=A+B/lambda^2` のCauchy式で近似し、587.6nmの屈折率差2.77e-4とAbbe V=90へ合わせた例示値を使用。一定圧力の理想気体として温度変化時の屈折率差を `T_ambient/T` で調整し、近軸光線 `d2x_perp/dz2 ~= -grad_perp(n)/n` を0.025m Euler stepで積分した。450/550/650nmの変位を比較し、色別screen samplingを実装する実益があるかを見た。

960×540の合成上昇plumeで450–650nmの最大変位分離は、300K背景に対する温度上昇20K・path1mで0.029px、80K・5mで0.107px、150K・10mで0.205px。画像差MAEは80K/5mで0.00089/255。合成条件の通常側では色分離は小さく、GPUの最初のHLSL版をRGB別屈折にする根拠は弱い。色縁が意図したlookである場合や、より長いpath/高勾配条件では再評価する。PNGは3波長をRGBへ割り当てて差を誇張表示するため、実際のカメラ色・分光応答とは一致しない。

レイを曲げる場合と初期平行rayのまま積分する場合の550nm差は、80K/5mでp95 0.00027pxだが最大17.9px、150K/10mではp95 0.00614px・最大67.9px。局所最大の外れは全体の高percentileと大きく違うので、単一maxを典型画質と誤読しない。同時に高勾配部や背景edgeに局所集中する可能性があり、GPU近似検討では熱源境界ROIのerror mapと画像差も確認する。高温・長距離条件はstraight thin-screenの限界が出る。

Abbe値は例示的で、湿度・圧力・実測分光校正、乱流やray/temperature couplingはない。step収束、GPU timestampも未測定。実験artifact/scriptは[heat-haze-2d spectral-ray study](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#可視光の分散とレイ曲がり)にある。

## 勾配fieldの格子解像度と位相誤差

温度勾配から作る屈折変位を低解像度格子で評価するとき、格子位相による誤差がどの程度かを調べた。300K背景・+80Kの滑らかなGaussian plumeから屈折率を作り、解析微分をreferenceにした。0.25/0.5/1/2 sample per output pixel per axisで格子上中央差分し、output pixel centerへbilinear補間。格子を0/0.25/0.5/0.75 pixel offsetした4位相を比較した。

温度riseの1%超をactive supportとすると、half-resolution/axis格子で変位誤差p95は位相に応じ0.00029〜0.00031px、full-resolutionは0.00005〜0.00008px。格子サンプル数はborder込みで出力画素の25.3%、名目勾配field計算を約75%省く。一方、quarter-resolution/axisはsupport p95約0.0013pxへ増えた。half-resolution phase0の道路画像RGB MAEは0.00186/255と小さいが、最大差は56/255で道路のsharp edgeへ局在した。平均だけでなくmaxまたはedge ROIも記録する。

これは解析的に滑らかな単一plumeと一枚の背景でのstatic CPU比較である。画像edgeの最大差は高周波背景のsubpixel sampling感度を含み、屈折field誤差だけを表す指標ではない。格子位相をx/y同じ量で動かしており、時間ちらつき、実写maskのaliasing、R8量子化、texture filtering/GPU実測は含まない。half-resolutionはHLSL比較の候補だが、算術計数から時間短縮を断定せず、GPU timestampと動画評価を追加する。[画像/JSON/script](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#温度勾配fieldの解像度と格子位相)。

## 温度textureの符号化精度

熱場そのものをGPU textureに置く場合、300K近辺の絶対温度FP16は0.25K刻みになる。300〜380Kの合成plumeで、絶対Kelvin FP16と、`deltaT/maxRise`をFP16またはR8/R16 UNORM保存して温度を再構成する案を比較した。絶対FP16のactive support変位error p95=0.0216px、温度上昇を正規化したFP16は0.00966px。R8 UNORMは1 byte/pixel・約0.314K刻みでp95=0.0216pxかつ最大RGB error 5 code、R16 UNORMは2 byteでerror p95=0px・maximum displacement 0.0137pxだった。浮動小数のabsolute rangeは低い温度差で精度を浪費するので、FP16を使う場合はambientからの差分を正規化して持つ案がよい比較開始点。

試験は滑らかなsynthetic fieldと単一backgroundのstatic CPU model。R8の平均画像差は極小だが局所edge差があり、GPU filtering、runtime、動的温度レンジ変化やsaturationを含まない。UNORM normalized riseを採る場合は最大riseの契約を明示し、clamp/out-of-range挙動を決める必要がある。HLSL texture format、sampler結果とGPU timestampを実機で追加確認する。[studyとscript](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#温度textureの符号化と精度)。

## 温度texture量子化の時間誤差

静止画のformat比較だけでは量子化値がフレーム間で切り替わる挙動を見落とすため、300〜380K合成plumeを18px/s、60fpsで0.3px/frame動かし31 frameを比較した。FP32 referenceに対する各frame displacement incrementの残差p95/p99は、absolute-K FP16で0.0305/0.0348px、normalized deltaT FP16で0.00966/0.00966px、R8 UNORMで0.0348/0.0410px、R16 UNORMで0/0.00966px。正規化FP16はabsolute FP16よりtemporal errorが小さく、R8はメモリ半減と引き換えにquantization thresholdによる時間誤差が増えた。R16のp95 zeroは高percentile tailが無い意味ではなく、p99は非zero。

これは固定形状の剛体subpixel移動で、時間変化する乱流や視覚flicker評価、GPU sampler/timestampは含まない。temporal residualはcandidateとreferenceのincrement差分である。motionとformat条件を変えた動画で再評価する前提のnumeric screenであり、format選定の最終基準ではない。[レンダー/JSON/script](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#温度texture量子化が動きへ与える影響)。

## 低解像度温度fieldの再構成sampler

moving heat fieldをhalf/quarter resolutionで保持するとき、nearest/bilinear/bicubic温度再構成後に勾配を計算する案と、低解像度で勾配を出してbilinearで拡大する案を比較した。18px/s、60fps、0.3px/frame、31 frameのCPU試験。half-resolutionの変位error p99はnearest/bilinear/bicubicで0.0492/0.0193/0.00966px、temporal increment residual p99は0.0273/0.0137/0.00966px。quarter-resolutionでもbicubicがこの合成profileでは低errorだったが、温度は298.58Kまでundershootしambient 300Kを下回った。half-resolution cubicの最小値も299.90K。

Bicubicはsmooth profileでerrorが小さくても、温度fieldにringingを足す。温度を物理量として守る場合にsample後clampが考えられるが、clamp位置でgradientが変わるので未検証。HLSLの初期sampler比較はbilinear temperature reconstructionが無難なbaseline、bicubicはovershoot/clampの追加評価対象。CPU SciPy bicubicはGPU samplerの時間や詳細実装と同じではない。結果は単一synthetic plume/backgroundとrigid motionに限定。[study/figure/script](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#動く低解像度温度fieldの再構成sampler)。

## 温度fieldから屈折画像へのHLSL prototype

normalized `deltaT/maxRise` textureをbilinear samplerで4近傍読み、ambient Kelvinを復元して理想気体/Gladstone–Dale近似の `n(T)` を計算し、central transverse gradientを薄層pixel displacementへ変換、backgroundをsRGB SRVからlinearでsampleするHLSL compute pathを作った。8×8 threadgroupで、Approximation constant-buffer lane追加後のDXC binaryはDXIL cs_6_0 5,304 bytesとVulkan 1.2 SPIR-V 4,676 bytes。CPU formula referenceの960×540、300K/+80K、5m pathはmax shift 5.60px、support 11.52%だった。

このsingle-pass案はprecomputed gradient field passを省く一方、温度textureをpixel毎に4 tapする。従ってsample数・binary byteから高速とは言えず、target GPUでtexture cache/bandwidthとend-to-end時間を測る必要がある。今はcompile-onlyでdispatch/device validation、API resource binding、画像parity、timestampは未確認。RGB sRGB SRVとRGBA8 UNORM UAVへの明示sRGB encode、温度texture linear format、constant buffer layoutをAPIへ接続するときに検証する。[shaderとCPU参照/compile report](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#温度上昇textureから屈折画像へのhlsl経路)。

## HLSLで温度勾配を都度計算するか再利用するか

temperature textureから屈折画像を作るsingle passは、pixel毎に温度fieldを4方向sampleして勾配を直接作る。代案のprecomputed gradient passは一度4方向sample+gradient texture書込みを行い、consumerでgradient/backgroundを読む。同一fieldを複数効果が共有するとき、余分な保存・pass費と再計算を比較するための名目payload modelを作った。

960×540のR16F温度、RGBA8 source/output、bilinear samplerが各4 texelを読むcacheなしworst-case計数では、directは52B/pixel/consumer。RG16F gradientはbuild 36B/pixel + consumerごと36B/pixelで、consumer 1/2/3のdirect比138.5/103.8/92.3%となる。3 consumerで初めてpayload model上有利。RG8 gradientなら2 consumer、RG32Fなら6 consumerでも損益逆転しなかった。この数値から実際の速度は分からない。hardware cache/filter tap reuse、pass dispatch、barrier、memory compressionやcullingで変わるため、同じ勾配を3箇所以上使う時点をGPU timestamp比較の候補にする。単一のheat-haze effectはsingle pass direct field samplingが簡潔なbaseline。

値はworst-case bilinear texel payloadモデルで、DRAM byte実測ではない。precision/error studyと合わせ、RG8を選ぶならgradient quantizationも品質基準内か別途確認する。resolution/format/consumerごとの再生成JSON/plot/scriptは[project study](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#直接温度sampleと勾配precomputeのpayload損益)。

## 深度edgeで屈折sampleが別layer色を混ぜる

2.5Dのcomposited backgroundをrefracted UVでbilinear sampleすると、foreground silhouetteを跨ぐ4 texelが前景/背景色を混ぜる。stylized roadに不透明sign planeを重ね、background/foregroundを4/1・8/2・16/4pxで異なる量だけwarp。通常bilinearの12px edge bandにおけるcross-layer weightは平均4.69/9.39/16.62%。source bilinear tapsを出力pixelのdepth classと同じものだけ選んでweightを再正規化し、weightがゼロなら元pixelへfallbackするedge-aware案ではclassをまたぐ色の寄与がなくなった。既知planeを独立warpして再合成するreferenceに対する全画面RGB MAEも、最大shiftで0.333から0.217 codeへ減った。

edge-aware tapは境界色漏れを減らすが、foregroundで隠れていたbackgroundを新たに出すことができないため、layer-separated referenceに一致せず、2.5D occlusion/parallax solveの代わりにはならない。正しいdisocclusionが必要ならsource color planesとmask/depthを別々に移動してcompositeする。simple depth-aware bilinearは単一合成画像warpの境界artifactを抑える補助案。

Synthetic signと一定horizontal shiftのCPU comparisonに限定。実写depth/scene, GPU branch/sampler costやdevice timingはない。詳細は[image/JSON/script](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#深度境界をまたぐbilinear屈折sampling)。

## Bicubic温度undershootをambientでclampする

bicubic再構成がambient以下へovershootしたため、temperature sample後に`max(T,T_ambient)`をとり、half/quarter resolutionの移動plumeを再評価した。clampは全screen画素の0.256%/0.715%で働き、298.58K/299.90Kまでのundershootを300Kに戻した。active supportの変位error p99はhalf/quarter 0.00966/0.02897pxのまま、temporal increment residual p99も0.00966/0.01366pxのままで、今回のsmooth plumeでは悪化が計測されなかった。

これはclampで一般にgradient artifactが生じない証明ではなく、smooth single profileで差が統計値に出なかった結果。fine heat features/noisy fieldではclamp境界がgradient discontinuityを作りうるため、その条件もHLSL GPU比較に含める。clamp + bicubicのshader samplerコスト、device timingは未測定。[再現artifact/script](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#bicubic温度再構成後のambient-clamp)。

## 屈折率のambient一次近似はどこまで使えるか

理想気体/Gladstone–Dale exact式 `n-1=Nref*T0/(T0+deltaT)` のper-neighbor reciprocalを省く候補として、ambientで一次Taylor展開した `n-1 ~= Nref-(Nref/T0)*deltaT` を調べた。300K、5m pathのsynthetic plumeで最大温度rise 20/80/150/240Kに対する変位誤差p99は0.023/0.338/1.10/2.50px。ambientに近い20Kでは誤差小だが、熱揺らぎ強度+80Kでは0.34px、より高温で急に増えた。一次式は高温部の屈折変化を過大にし、default physics modelにはexact reciprocalを保持する。

DXC compile variantのbinary差はDXIL −80B、SPIR-V −112Bに留まり、実行時間改善は未知。80K条件のlinearized renderはexactに対しRMSE 0.826/255、最大差140 codeであるため、byte差と引き換えにする画質損失が大きい。constant bufferに`Nref/T0`の事前値を足しても、適用条件が狭くdefault採用には不十分。CPU合成画像とDXC compileのみでGPU timingはない。[study](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#逆温度式のambient一次近似)。

## 2-plane屈折HLSL prototype

depth edge研究を2.5D実装候補へ進め、background/foreground color planeを異なるdepth factorで屈折sampleし、foreground maskも同じforeground UVで再sampleして合成する8×8 compute shaderを追加。温度上昇field4 samples + background/foreground/mask各1で7 logical sample operations per output pixel。DXCでDXIL 5,780B、Vulkan 1.2 SPIR-V 5,856Bをcompileした。CPU formula referenceはroadとsynthetic sign、foregroundよりbackgroundに強い屈折を適用し、単一composite warpとの差が平均0.0128/255・最大43 codeとなった。

layer別renderなら別plane色を保ち、maskを移動してdisocclusionを一部埋めるが、元source plane画像に隠れた領域のpixelsが存在しない場合は完全復元できない。depth mapだけの2D compositeとmulti-plane sourceを区別する。2-plane方式は一枚sourceよりtexture samplesやmemory traffic増加があるため、実写quality gainが必要な素材でGPU timestampと比較する。compile/CPU formulaのみでGPU dispatchやcamera calibrationは未検証。[shader and sample](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#2-plane-hlsl屈折と再合成)。

## 2-plane方式を使うparallax gapの目安

2-plane HLSLのsampling負荷を画質差で正当化する目安として、background shift 4/8/12/16pxとforeground/background shift gap 0/1/2/4/8/12pxをsynthetic sign・roadでsweepした。Linear-light plane warp/compositeとsingle composited-image warpのsilhouette 12px edge bandで、gap 0は16px背景shiftでもMAE 0.0028 code。gap 1/2pxはRGB p95 0 code、gap4pxで約9.98 code、gap8pxで約96 codeとなり、multi-planeの違いが見えやすくなる。

これはこのsignのmask/colorとsilhouette edgeだけであり、p95 code値は普遍的な知覚閾値ではない。だが見込まれるforeground/background disparityが数pixel以上なら2-plane renderを評価し、parallaxが小さいなら単一composite pathをbaselineにする判断材料になる。CPU linear-light sweep、hidden layer color既知、GPU timingなし。[chart/data/reproducer](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#2-plane経路が必要になるparallax-gap)。

## plane projection ratioをGPU外で計算する

2-plane parallaxで`factor=max(0,1-z_heat/z_plane)`は固定layerごとにframe内不変なので、API/CPUで一度計算しconstant bufferへ置く候補をDXCでcompile比較。runtime ratio版からprecomputed factor版へ切替えるとDXIL binary 5,780→5,704B、SPIR-V 5,856→5,588B。DXIL IRのfdiv数は10→8で、背景/前景の2 plane ratio divisionsをGPU invocationごとに行わずframeごと2回host計算する算術形になる。

これはDXIL intermediate IR内命令数であり、最終ISAや実速度の測定ではない。`LayerDepths.xy`がdepth meterからprojection factorへ意味変更するため、host bindingもvariantに揃える。温度逆数とmax displacement capのdivisionは依然shaderにある。GPU frame-time/perf差、device parityは未測定。[compile study](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#layer-projection-factorをconstant-bufferへ事前計算)。

## Exact屈折index差をpairwise reciprocalでまとめる

4方向それぞれで`n(T)=1+Nref*T0/T`を評価してから差分にする代わりに、恒等式 `1/T_R-1/T_L=(T_L-T_R)/(T_L*T_R)`で各軸の屈折率差を直接計算。屈折モデル自体はexactだが、float32演算順序と丸めは変わる。DXC DXIL IRの`fdiv`は10→8、projection ratioをhost事前計算したvariantと合わせれば6。DXIL byte数は5,780→5,764→5,688、SPIR-Vは5,856→5,820→5,552。

float32 pairwiseとfour-indexの差はp95約0.046pxだが、同じFP32温度samplesから作るfloat64 exact central differenceと比較するとpairwiseのdisplacement error p95=6.6e-8px、four-indexは0.046pxだった。31 frame 0.3px/frameのmoving plumeでもpairwise temporal increment residual p95=6.5e-8px、four-indexは0.069px。four-indexはn≈1の近接値減算でcancellationし、pairwiseはFP32でもこの条件の高精度参照へ近い。これを受けHLSL defaultをpairwise ONへ変更し、four-indexをmacro=0のcomparison variantへ残した。GPU ISA/timing/parityは未確認。temperature denominatorは正のKelvin fieldが前提。[compile/CPU comparison](https://github.com/lagmajin/heat-haze-2d/blob/main/docs/production-rendering.md#reciprocal差の恒等式で温度index評価をまとめる)。

## Pairwise index-gradientのtemporal精度

31 frame、60fps、0.3px/frame moving plumeで、same FP32 temperature samplesからfloat64で計算したn(T) central differenceを高精度参照にした。pairwise shader-formula CPU FP32の変位p95は6.58e-8px、隣接frame increment residual p95は6.46e-8px。four-index float32の対応値は0.0460pxと0.0690px。frame image MAE p95はpairwise-vs-float64で2.57e-6/255、four-index-vs-float64は0.00283/255。

この高精度参照はfloat32 sampled temperature textureを保持したままindex/difference演算をfloat64で評価し、入力fieldのsampling/temperature storage errorを除いて算術丸めを比較する。one smooth plume/backgroundだけで、real HLSL GPU arithmetic、temporal turbulence、perceptual flickerは未試験。[JSON/render/chart/script](https://github.com/lagmajin/heat-haze-2d/blob/main/assets/thermal-pairwise-gradient-temporal-study.json)。

FP16温度保存誤差とpairwise演算を組み合わせた追加比較では、80Kで正規化したdelta-temperature binary16をKelvinへ戻し、same 31-frame plumeをFP32＋pairwise基準と比べた。delta FP16＋pairwiseは変位p95/p99/max=0.00491/0.00819/0.01459px、時間増分残差p99=0.01175px。delta FP16でもfour-indexを使うと変位p95=0.04621px、時間残差p99=0.07106pxに悪化。絶対Kelvin FP16＋pairwiseは0.09442px / 0.13958px。画像MAE p95はdelta FP16＋pairwise 0.000218/255、absolute FP16＋pairwise 0.00481/255。

これはpairwise式がstorage quantizationを消すという意味ではない。FP16入力由来の誤差は残るが、`n≈1`同士を引くfour-index演算の追加丸めを避ける。16-bit温度fieldでは正規化delta-temperatureを保存し、sample後にambient Kelvinを足してpairwise差を計算する構成がこの合成条件で最も安定。CPU float32＋binary16 round-tripで、GPU texture filter/timestamp、時間変化する乱流、主観評価は未検証。[結果と画像・script](https://github.com/lagmajin/heat-haze-2d/blob/main/assets/thermal-fp16-pairwise-interaction-study.json)。

## ビューア側の検証

PyroLab の tools/test_view.py が合格した。揺らぎ・露出・周辺減光・グレアのスライダーが決定的で元に戻ること、熱のない場では揺らぎが画像を変えないこと、埋め込んだ障害物が中央に描かれることを確認する(出力は「PASS viewer lens and obstacle passes are deterministic」)。Playwright と Chromium が必要で、今回は一時 venv で実行した。
