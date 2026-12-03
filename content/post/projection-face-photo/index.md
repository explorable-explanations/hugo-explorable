---
title: "顔の画像で学ぶ地図投影法"
description: "顔写真やGeoJSONを地図投影して、投影法ごとの歪みの違いを体感できるインタラクティブコンテンツ。"
slug: "projection-face-photo"
date: 2026-05-19
weight: 1
categories: "contents"
address:
image: "images/cover.png"
---

同じ顔写真や世界地図のまま投影法を切り替えると、どこが伸び、どこが縮むかを見比べられます。まずは世界地図のサンプルで、メルカトル図法とモルワイデ図法を試してみてください。

{{< external-link-card
    work_id="projection-face-photo"
    url="https://projection-face-photo.explorable-explanations.com/?lang=ja"
    title="顔の画像で学ぶ地図投影法"
    image="images/cover.png"
    site="projection-face-photo.explorable-explanations.com"
    description="顔写真・Webカメラ・GeoJSONを使って、複数の地図投影法の歪みを比較できるデモ。"
>}}
{{< /external-link-card >}}

## 世界地図で面積を比べる

画像サンプルの「世界地図」を選び、画面上部でメルカトル図法からモルワイデ図法に切り替えます。世界全体が楕円に収まったら、グリーンランドとアフリカの大きさを両方の図法で見比べてください。メルカトル図法では高緯度ほど面積が拡大し、モルワイデ図法では面積の比が保たれます。「投影法情報」を開くと、選んだ図法の性質を確認できます。

## 顔写真で形を比べる

自撮り写真のサンプルのほか、手元の PNG・JPEG、Web カメラ、GeoJSON を使えます。入力と回転をそのままにして、8種類の投影法を切り替えてみてください。見慣れた顔なら、目の形や輪郭が伸びる場所を見つけやすくなります。

## 参考・出典

- [NASA Visible Earth – Blue Marble](https://visibleearth.nasa.gov/images/57752/blue-marble-land-surface-shallow-water-and-shaded-topography)
- [Alex Woodruff – face.geojson](https://gist.github.com/awoodruff/9216081#file-face-geojson)
- [GitHub – projection-face-photo](https://github.com/n1n9-jp/projection-face-photo)
