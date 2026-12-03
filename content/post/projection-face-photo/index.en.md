---
title: "Learning Map Projections with Face Photos"
description: "Interactive content for projecting face photos or GeoJSON and experiencing distortion across map projections."
slug: "projection-face-photo"
date: 2026-05-19
weight: 1
categories: "contents"
address:
image: "images/cover.png"
---

Keep the image fixed and change the projection. Try the same face or world map in Mercator and Mollweide to see where its outline stretches or narrows.

{{< external-link-card
    work_id="projection-face-photo"
    url="https://projection-face-photo.explorable-explanations.com/?lang=en"
    title="Learning Map Projections with Face Photos"
    image="/p/projection-face-photo/images/cover.png"
    site="projection-face-photo.explorable-explanations.com"
    description="Compare distortion across map projections using face photos, webcam input, or GeoJSON."
>}}
{{< /external-link-card >}}

## Try it with the world map

Select **World Map** from the image samples, then switch from Mercator to Mollweide. The world now fits inside an ellipse. Near the poles, compare Greenland with Africa across the two views. Mercator enlarges high latitudes, while Mollweide preserves relative area. Open the projection information panel to read what each projection preserves.

## Try it with a face

Choose the sample portrait or supply a PNG, JPEG, webcam image, or GeoJSON file. Keep the input and rotation fixed as you switch among the eight projections. A familiar face makes changes in the shape of the eyes and outline easier to spot.

## Sources

- [NASA Visible Earth – Blue Marble](https://visibleearth.nasa.gov/images/57752/blue-marble-land-surface-shallow-water-and-shaded-topography)
- [Alex Woodruff – face.geojson](https://gist.github.com/awoodruff/9216081#file-face-geojson)
- [GitHub – projection-face-photo](https://github.com/n1n9-jp/projection-face-photo)
