SVG resources is preferrred since `VectorDrawableCompat` can enough to support for the min sdk version 21 in this app. SVG icons can be found in the [material site](https://material.io/tools/icons/).

If custom icons are needed, vector graphics can be created by Sketch(paid, cheaper), Adobe Illustrator (paid, expensive) or Inkscape (free). 

The steps for creating usable vector drawable is roughly:
- create your design using any design tools mentioned above (or any other tools)
- export as **svg**
- import **svg** into Android Studio, this will turn into a drawable xml
- use drawable in `ImageView` like [here](https://github.com/worker8/Pixels/blob/98bf611db28bf2f406576058cc4b981ddf14f1d6/app/src/main/res/layout/_navigation_night_mode.xml#L15)


##### Theming
Since theming is fun, so this app is built with the capability to change theme in the future. To achieve, don't use resources directly. 

Don't :point_down: :no_good_woman:  
`android:background="@color/blue"`

Do :smiley: 
`android:background="?pixelBackgroundColor"`