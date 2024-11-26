## Welcome to the SVGIconFontImageList guide (VCL+FMX)

### Actual official version 4.3.0 (VCL+FMX)

| Component | Description |
| - | - |
| ![SVGIconImageCollectionComponentIcon.png](./Packages/SVGIconImageCollectionComponentIcon.png) | **TSVGIconImageCollection** is collection of SVG Images for Delphi to provide a centralized list of images for SVGIconVirtualImageLists (only for VCL) |
| ![SVGIconVirtualImageListComponentIcon.png](./Packages/SVGIconVirtualImageListComponentIcon.png) | **TSVGIconVirtualImageList** is a special "virtual" ImageList for Delphi linked to an SVGIconImageCollection (only for VCL) to simplify use of SVG Icons (resize, opacity, grayscale and more...) |
| ![SVGIconImageComponentIcon.png](./Packages/SVGIconImageComponentIcon.png) | **TSVGIconImage** is an extended Image component for Delphi (VCL+FMX) to show any SVG image directly or included into a an SVGIconImageList with all functionality (stretch, opacity, grayscale and more...) |
| ![SVGIconImageListComponentIcon.png](./Packages/SVGIconImageListComponentIcon.png) | **TSVGIconImageList** is an extended ImageList for Delphi (VCL+FMX) with an embedded SVG image collection. Use this component to simplify replace of ImageList for older Delphi Apps and obtain auto-scaling of Icons! |

## Now you can search and download Icons directly from the WEB!

From version 4.3 an integrated service is now available in the component editor to download SVG icons from the WEB, via the API provided by [iconify.design](https://iconify.design/).

Now you can select "Add from WEB" in the Component Editor: a new form to search and Download from the WEB is available for both VCL and FMX Platforms.

![SVG_REST_Client_Search](./Demo/Images/SVG_REST_Client_Search.jpg)

Read the [wiki page](https://github.com/EtheaDev/SVGIconImageList/wiki/RESTAPISearch) to understand how to easily download SVG icons from the WEB and include them in the SVGIconImageList or SVGIconImageCollection.


## Important notice

From version 4.0, **TSVGIconVirtualImageList** inherits from **TVirtualImageList** (using Delphi 10.3 to latest). For previous Delphi versions **TSVGIconVirtualImageList** inherits from **TSVGIconImageListBase**.

An important difference is that a TVirtualImageList may use and create only a subset of the images in the collection.

Although, the standard TVirtualImageList does not have the FixedColor, GrayScale, ApplyToRootOnly and Opacity properties, these properties exist at the TSVGIconImageCollection and they would be reflected on the linked TVirtualImageList, but if you change those properties at collection level, all the VirtualImageList linked changes!

For this reasons, now TSVGIconVirtualImageList have also FixedColor, GrayScale, ApplyToRootOnly and Opacity properties, so you can setup those properties only at VirtualImageList level, and you can share the same TSVGIconImageCollection from many VirtualImageList with different poperties, as you can see in the new SVGIconVirtualImageListDemo.

For this reason, if you are using those components from Delphi 10.3, the recommended combination should be **TSVGIconImageCollection + TSVGIconVirtualImageList**.

Don't forget also the importance of PreserveItems when you have a large ImageCollection with many linked Actions. Without setting this property to "True", everytime you add or remove an icon in the collection, you have to check and change the ImageIndex of all the Actions.

Another feature available from Delphi 10.4 version, is that **TSVGIconImageCollection** inherits from TCustomImageCollection, so you can also use it with the TVirtualImage component and place SVG icons into the TControlList component, as explained [here...](https://github.com/EtheaDev/SVGIconImageList/wiki/TControlList-with-SVGIconImageCollection)

## Choose your preferred SVG engine!

There are three implementation:

- **Native Delphi Image32** (default), uses Image32 library by Angus Johnson

- Using **Skia4Delphi** library, a cross-platform 2D graphics API based on Google's Skia Graphics Library

- A wrapper to the native Windows **Direct2D** implementation

## Index help guide

Go to the [Index](Index) of the guide form complete support!

## Performance comparison

This table shows the performance of the three rendering engines tested with SVGExplorer, using a significant amount of icons from different sets, rendered at 128x128 pixels.

Count | Icon set        | Image32 |    D2D |Skia4Delphi|
  --: | :--             |     --: |    --: |     --:   |
 997  | Font-Awesome    |  1265ms | 1453ms |  1172ms   |
 654  | Papirus         |  2750ms<sup>(1)</sup> |  937ms | 1266ms<sup>(1)</sup> |
5366  | Material-Design | 11015ms | 12001ms | 10688ms   |

As you can see, the three engines perform differently depending on the icons and their complexity.

<sup>(1)</sup>Notice that Image32 and Skia4Delphi are the only engines capable of rendering blur effect (that is always slow to calculate): this is the reason of "slow" performance to render Papirus icons that contains blur effect.

### Available from Delphi XE3 to Delphi 12 (VCL and FMX Platforms)

![Delphi 12 Support](./Demo/Images/SupportingDelphi.jpg)

Related links: [embarcadero.com](https://www.embarcadero.com) - [learndelphi.org](https://learndelphi.org)

**Sample image of VCL version**

![Sample.jpg](./Demo/Images/Sample.jpg)

**Sample image of FMX (Windows) version**

![SampleFMX.jpg](./Demo/Images/SampleFMX.jpg)

**Sample images of the VCL SVGText-property editor (VCL and FMX)**

![SVGTextPropertyEditor.jpg](./Demo/Images/SVGTextPropertyEditor.jpg)

![SVGTextPropertyEditorFMX.jpg](./Demo/Images/SVGTextPropertyEditorFMX.jpg)

### UTILITIES

The [SVG Viewer Demo](https://github.com/EtheaDev/SVGIconImageList/wiki/SVG-Viewer-(VCL)) is useful to check the rendering quality of the engines available.

The [SVG Icon Explorer](https://github.com/EtheaDev/SVGIconImageList/wiki/SVGIconExplorer) utility is useful to explore and preview your svg image collections.

You can use [SVG Shell Extensions](https://github.com/EtheaDev/SVGShellExtensions) if you want to see your icons directly into Windows Explorer or you want to edit them using a powerful **SVG Text Editor**.

## Integration into Windows Shell

You can use [SVG Shell Extensions](https://github.com/EtheaDev/SVGShellExtensions) if you want to see your icons directly into Windows Explorer or you want to edit them using a powerful SVG Text Editor.

![SVG Shell Extensions Preview](https://github.com/EtheaDev/SVGShellExtensions/blob/main/Images/PreviewThumbnailsLight.png)

## Demos

The [VCL Demo](Demo-(VCL)) is located into specific Delphi version folder: Demo\DXXX\SVGIconImageListDemo.dpr

![https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/Demo.jpg](https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/Demo.jpg)

With the demo you can resize icons at any dimension, change VCL style to check visibility on different colors, apply GrayScale effect or Fixed Color effect and resize SVGIconImage to se a perfect rescaling of icons.

The [FMX Demo](Demo-(FMX)) is located into specific Delphi version folder: Demo\DXXX\SVGIconImageListDemoFMX.dpr

![https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/DemoFMX.jpg](https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/DemoFMX.jpg)

With the demo you can see the icons at different dimension, into ListBoxitems, and into different TGliph with perfect rescaling of icons. You can apply GrayScale effect or Fixed Color Effect.

Those Demos uses a sample of free SVG Icons from "Icons8", stored into Demo/flat-color-icons folder.

## License

Licensed under the [Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0), (the "License")

### THANKS TO

These components uses the followin libraries:

- Image32 library by [Angus Johnson](https://angusj.com/image32/Docs/_Body.htm)

  These files are included in the Image32/Source and Image32/source/Image32_SVG folders

  Copyright [Boost Software License Version 1](https://www.boost.org/LICENSE_1_0.txt)

- Skia4Delphi Library by [the autohors](https://skia4delphi.org/)

  These files are included in the Skia4Delphi/Source folder

  Copyright [MIT-License](https://github.com/skia4delphi/skia4delphi?tab=MIT-1-ov-file)

Many thanks to **Vincent Parrett** and **Kiriakos Vlahos** for their great contibution.
