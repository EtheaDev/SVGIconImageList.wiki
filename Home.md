## Welcome to the SVGIconFontImageList guide (VCL+FMX)

### Actual official version 2.2.5 (VCL+FMX)

| Component | Description |
| - | - |
| ![https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconImageCollectionComponentIcon.png](https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconImageCollectionComponentIcon.png) | **TSVGIconImageCollection** is collection of SVG Images for Delphi to provide a centralized list of images for SVGIconVirtualImageLists (only for VCL) |
| ![https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconVirtualImageListComponentIcon.png](https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconVirtualImageListComponentIcon.png) | **TSVGIconVirtualImageList** is a special "virtual" ImageList for Delphi linked to an SVGIconImageCollection (only for VCL) to simplify use of SVG Icons (resize, opacity, grayscale and more...) |
| ![https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconImageComponentIcon.png](https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconImageComponentIcon.png) | **TSVGIconImage** is an extended Image component for Delphi (VCL+FMX) to show any SVG image directly or included into a an SVGIconImageList with all functionality (stretch, opacity, grayscale and more...) |
| ![https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconImageListComponentIcon.png](https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconImageListComponentIcon.png) | **TSVGIconImageList** is an extended ImageList for Delphi (VCL+FMX) with an embedded SVG image collection: **the VCL component is deprecated**, we recommend to use SVGIconImageCollection + SVGIconVirtualImageList also for older Delphi versions! |

## Installation

Clone repository, open Package Group "SVGIconImageGroupPackages.groupproj" of your Delphi version located in: SVGIconImageList\Packages\DXXX.

Build RunTime package: SVGIconImageList_DXXX

Install DesignTime package: dclSVGIconImageList_DXXX

**Remember to add those folders to Search Path:**

_{InstallDir}\Source_

_{InstallDir}\Svg_

## Very important notice:

**TVirtualImageList** (available from D10.3) and **TSVGIconVirtualImageList** both use images from **TSVGIconImageCollection**. An important difference is that native **TVirtualImageList** may use and create only a subset of the images in the collection, whereas TSVGIconVirtualImageList creates all images of the collection everytime it is needed (e,g. DPI change), which is slower and consumes more memory.

Although TVirtualImageList does not have the FixedColor, GrayScale and Opacity properties, these properties exist at the TSVGIconImageCollection and they would be reflected on the linked TVirtualImageList.

We advise that TSVGIconVirtualImageList should be used only for versions of Delphi before 10.3.

From D10.3 version, the **TSVGIconImageCollection** inherits from TCustomImageCollection, so you can also use it with the TVirtualImage component and place SVG icons into the new TControlList component (available from Delphi 10.4.2), as explained [here...](https://github.com/EtheaDev/SVGIconImageList/wiki/TControlList-with-SVGIconImageCollection)

### Index help guide

Go to the [Index](Index) of the guide form complete support!

### Choose your preferred engine
There are three implementation: the "Delphi one" based on Martin's work which is using GDI+, the native Windows one which is using Direct2D or the new "Cairo" wrapper, as explained [here.](Choice-of-Factories-(Direct-2D-or-GDI-))

### Delphi versions supported

The VCL components are compatible with Delphi versions starting from Delphi XE6 to actual version.

The FMX components are compatible with Delphi versions starting from Delphi 10.2 to actual version. Now the only platform supported is Windows!

In this repository you can find all the sources of components and some demos.

## Preview ##
This image shows the component editor and the Demo (VCL version)
![https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/Sample.jpg](https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/Sample.jpg)

This image shows the VCL SVGText-property editor
![https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/SVGTextPropertyEditor.jpg](https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/SVGTextPropertyEditor.jpg)

This image shows the component editor and the Demo (FMX version)
![https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/SampleFMX.jpg](https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/SampleFMX.jpg)

## Quick overview of SVGIconImageList VCL Version ##

Use the [advanced Component Editor (VLC)](Component-Editor-(VCL)) to easily create your SVG Icons, loading from files or settings SVGText property. You can also define categories for icons.

![https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/ComponentEditor.jpg](https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/ComponentEditor.jpg)

Resize Icons at any pixel size settings Size (or Width and Height) of the ImageList.

## From D10.3: use TSVGIconImageCollection with native TVirtualImageList ##

![https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/NativeVirtualImageList.jpg](https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/NativeVirtualImageList.jpg)

For recent versions of Delphi the recommended combination should be **TSVGIconImageCollection + TVirtualImageList**. Don't forget also the importance of PreserveItems when you have a large ImageCollection with many linked Actions. Without setting this property to "True", everytime you add or remove an icon in the collection, you have to check and change the ImageIndex of all the Actions.

## SVG Icon Explorer Utility

The [SVG Icon Explorer](SVGIconExplorer) utility is located into SVGExplorer folder

![https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/SVGIconExplorer.jpg](https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/SVGIconExplorer.jpg)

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

## Contributors

We want to thanks **Vincent Parrett** and **Kyriakos Vlahos** for their great contribution to this project!
