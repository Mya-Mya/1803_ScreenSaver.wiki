## 概要
数学平面とDxLib平面の間に視覚的な互換性を実現する。

## 関数とパラメータ
### コンストラクタ(Ext, ShiftX, ShiftY)
*  **Ext**  DxLib平面の数学平面に対する拡大率。
*  **ShiftX**  DxLib平面上での横方向の位置修正。右向きに正。0のままだとDxLib平面のウィンドウ内に表示される領域は数学平面の第1,4象限となる。
*  **ShiftY**   DxLib平面上での縦方向の位置修正。下向きに正。0のままだとDxLib平面のウィンドウ内に表示される領域は数学平面の第3,4象限となる。

## 下から編集してね
+double toX 数学→DxLib
+double toY 数学→DxLib
+double fromX DxLib→数学
+double fromY DxLib→数学

## 例題 y=x^2をDxLib画面(1000,1000)内に大きく表示
`FromMathPlane inst(1000,500,1000)` 第1象限と第2象限が等しく見えるように調整
`for(DxX=0 ;DxX<1000 ;DxX++)` DxLib画面内、つまりx座標0から1000まで描画したい
`MathX = inst.fromX (DxX)` DxLib平面のx座標を数学平面のx座標に変換
`MathY = MathY^2` 数学平面のx座標から数学平面のy座標を算出するというただの数学。
`DxY = inst.toY (MathY) ` 数学平面のy座標をDxLib平面のy座標に変換
> この時点での(DxX,DxY)が例題の放物線上を通る点となる

