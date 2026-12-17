[目次](../README.md) / 色管理

# HDR の RGB を SDR の色域へ収めるとき、何を保つ？

色域外のRGBを各成分ごとに `[0,1]` へクリップすると、明部や高彩度の色のチャンネル比が崩れる。SDR出力では、トーン圧縮と色域圧縮を明確に分け、何を保って何を捨てたかを確認する。

## 色域への彩度収縮

ArtifactStudio の比較実験は、線形 Rec.709 原色の乗算済み RGBA32F を入力に、alphaでRGBを割ってから補正し、最後に再びalphaを掛けた。候補の1つは色の相対輝度

$$
Y=0.2126R+0.7152G+0.0722B
$$

を求め、$Y$ を出力範囲内へ置いた中立軸 $(Y,Y,Y)$ へ、色差ベクトルを縮める。

$$
\mathbf{d}=\mathbf{c}-Y,\quad
u=\max\left(\frac{\max(0,d_R,d_G,d_B)}{1-Y},\frac{\max(0,-d_R,-d_G,-d_B)}{Y}\right),\quad
s=1/\max(1,u),\quad
\mathbf{c}'=Y+s\mathbf{d}
$$

分母が0になる境界 $Y\le0$ または $Y\ge1$ は黒または白へ写す。$0<Y<1$ では出力成分を色域内へ入れながら線形輝度を保ち、彩度（中立軸からの距離）を必要なだけ縮める。これは hard-fit の要約式で、知覚的に最適な色相・彩度を保証しない。

シェーダーにはさらに soft-fit 分岐があり、使用率 $u>0.8$ で $s=(1-0.04/(u-0.6))/u$ とし、境界へ達する前から圧縮を始める。$u=0.8$ では hard-fit と連続し、$u=1$ では $s=0.9$ となって色を色域境界の内側へ置く。実験表の「緩い輝度肩＋彩度圧縮」は前段の輝度肩を含むlook全体の結果なので、soft-fitだけの寄与とは読めない。

## 実験で見えたトレードオフ

公開されたGPU評価は、CC0の人物・森林・ネオン・街灯の4画像を長辺768へ縮小し、線形Rec.709、透明境界を含むRGBA32Fで比較した。静止画と露出±1 EVを含む120条件はGPU融合/独立の一致、CPU式許容差、alpha保持を通過した。これは画像4点の静止・合成入力であり、実写動画や製品の評価ではない。

| 方法 | 人物画像の黒画素 | 白画素 | 顔ROIの色差方向 p95 | 観察 |
|---|---:|---:|---:|---|
| 従来の複合補正 | 30.046% | 1.937% | 30.00° | 表示後に黒側へ潰れ、マゼンタ寄り |
| 色成分の単純クリップ | 30.046% | 1.937% | 68.73° | 画素値の範囲は収まっても、見た目のクリップを解消しない |
| 緩い輝度肩＋彩度圧縮 | 0.173% | 0% | <0.001° | 黒白の飽和を抑えた。顔の輝度中央値は0.0561から0.0691へ変化 |
| 最大成分ベースの色比維持 | 0.049% | 0% | 0.0092° | 色比は保つ方向だが、人物の頬がオレンジ寄り |

色差方向は低彩度画素を除外したROI内の指標で、色差量や肌色の好みを直接表す値ではない。これらは自動指標と目視の例で、独立した評価者の嗜好テストではない。

同実験の別候補は輝度が1を超える部分を彩度0へ押しつぶし、高輝度の赤線を灰色にした。別候補の赤抑制は暖色の肌を自然に見せたが、複合補正の露出・色相操作も一緒に変わっており、改善を赤保護だけの効果とは結論できない。

## ACES 2 の色域圧縮とは別の処理

ACES 2 の Output Transform は、作業値の単純なRGBクリップや上記の線形輝度中心フィットではない。公式技術資料では Hellwig 2022 の知覚モデルを使い、色相を固定した断面上で色彩度 $M$ と明るさ $J$ を扱い、色域圧縮の前後にトーンスケール・彩度圧縮、後段に白リミットと表示符号化を置く。圧縮は逆変換可能な構成を目指すが、非常に明るい彩度色の白への移行を滑らかにするため、閾値より上の部分は反復近似で逆変換する。

したがってこの実験の Rec.709 hard-fit や soft-fit は、ACES Output Transform の近似でも互換実装でもない。ACESの表示結果が必要なら、対応するバージョンの Output Transform と表示設定を使い、単独の色域圧縮関数だけを取り出さない。

## 運用上の位置づけ

- 各チャンネルの単純クリップ、輝度保存型の彩度収縮、最大成分ベースの色比保存は、同じ見た目にならない。何の保持を優先するか、素材と納品ビューで選ぶ。
- 色域収縮は出力表示用の境界で行う。シーンリニアのHDR中間バッファや、後段で再合成する素材を早期に `[0,1]` へ狭めない。
- 評価にはコード値の黒白割合だけでなく、連続階調、色相方向、彩度、ハイライトの形、透明エッジを含める。
- この実験は線形Rec.709作業値と特定のSDR表示を対象にした。ACES Output Transformや別ディスプレイ色域へ適用できると示したものではない。

## 参考資料

- [ArtifactStudio: Gamut Mapping Plan](https://github.com/lagmajin/ArtifactStudio/blob/cbc0f80b70fe697bae95fede806dd88379677183/experiments/ImageAlgebraLab/ColorGrade/GamutPlan.md)
- [ArtifactStudio: Photo Results](https://github.com/lagmajin/ArtifactStudio/blob/cbc0f80b70fe697bae95fede806dd88379677183/experiments/ImageAlgebraLab/ColorGrade/PhotoResults.md)
- [ArtifactStudio: Gamut shader](https://github.com/lagmajin/ArtifactStudio/blob/cbc0f80b70fe697bae95fede806dd88379677183/experiments/ImageAlgebraLab/ColorGrade/Gamut.hlsl)
- [ACES: Invertible Gamut Compression](https://docs.acescentral.com/system-components/output-transforms/technical-details/gamut-compression/)
