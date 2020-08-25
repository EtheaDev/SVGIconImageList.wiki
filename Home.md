## Welcome to the SVGIconFontImageList guide (VCL+FMX)

### Actual official version 2.0 (VCL+FMX)

| Component | Description |
| - | - |
| ![https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconImageCollectionComponentIcon.png](https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconImageCollectionComponentIcon.png) | **SVGIconImageCollection** is collection of SVG Images for Delphi to provide a centralized list of images for SVGIconVirtualImageLists (only for VCL) |
| ![https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconVirtualImageListComponentIcon.png](https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconVirtualImageListComponentIcon.png) | **SVGIconVirtualImageList** is a special "virtual" ImageList for Delphi linked to an SVGIconImageCollection (only for VCL) to simplify use of SVG Icons (resize, opacity, grayscale and more...) |
| ![https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconImageComponentIcon.png](https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconImageComponentIcon.png) | **SVGIconImage** is an extended Image component for Delphi (VCL+FMX) to show any SVG image directly or included into a an SVGIconImageList with all functionality (stretch, opacity, grayscale and more...) |
| ![https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconImageListComponentIcon.png](https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconImageListComponentIcon.png) | **SVGIconImageList** is an extended ImageList for Delphi (VCL+FMX) with an embedded SVG image collection: **this component is deprecated**, we recommend to use SVGIconImageCollection + SVGIconVirtualImageList also for older Delphi versions! |

## Very important notice:

TVirtualImageList (available from D10.3) and TSVGIconVirtualImageList both use images from TSVGIconImageCollection. An important difference is that TVirtualImageList may use and create only a subset of the images in the collection, whereas TSVGIconVirtualImageList creates all images of the collection everytime it is needed (e,g. DPI change), which is slower and consumes more memory.

Although TVirtualImageList does not have the FixedColor, GrayScale and Opacity properties, these properties exist at the TSVGIconImageCollection and they would be reflected on the linked TVirtualImageList.

We we advise TSVGIconVirtualImageList is of use, only for versions of Delphi before 10.3 (except if you want to mix styles, which as discussed makes no sense). For recent versions of Delphi the recommended combination should be TSVGIconImageCollection+ TVirtualImageList. Don't forget also the importance of PreserveItems when you have a large ImageCollection with many linked Actions. Without this property everytime you add or remove an icon in the collection, you have to check and change the ImageIndex of all the Actions.

### Index help guide

Go to the [Index](Index) of the guide form complete support!

### Choose your preferred engine
There are two implementation: the pascal one based on Martin's work which is using GDI+ and the native Windows one which is using Direct2D﻿, as explained [here.](Choise-of-Factories-(Direct-2D-or-GDI-))

### Flexible as a VirtualImageList

A single SVGIconImageList can draw icons in SVG format at any resolution as made by using a TVirtualImageList+TImageCollection.  The ImageList, placed on a form, scales automatically when DPI changes.

If you want a full support for High-DPI in a multi-form application on multi-monitors, you must use a single TSVGIconImageCollection into a centralized resource (like a Datamodule) and add a TSVGVirtualImageList (connected to this Collection) on every form of your app.

| TVirtualImageList | TSVGIconVirtualImageList | Differences | 
| ------------- | ------------- |-|
| TImageCollection | TSVGIconImageCollection | Collection of source images. |
| AutoFill  | (none) | ImageList is always filled with all the Icons of the Collection |
| AutoFillMode  | GrayScale | AutoFill=afmDisabled is equivalent to GrayScale property|
| DisabledGrayScale | DisabledGrayScale | Same as TVirtualImageList |
| DisabledOpacity | DisabledOpacity | Same as TVirtualImageList |
| DisableSuffix | (none) | not implemented |
| Height | Height | Same as TVirtualImageList |
| Width | Width | Same as TVirtualImageList |
| (none) | Size | A simple way to setup Width and Height |
| Images | Images | Same as TVirtualImageList | 
| Scaled | Scaled | Same as TVirtualImageList | 
| (none) | Opacity | A simple way to set Opacity for all icons |
| (none) | FixedColor | A simple way to set a fixed color for all icons |
| (none) | GrayScale | A simple way to set all icons to grayscale colors |   

The VCL components are compatible with Delphi versions starting from Delphi XE4 to actual version.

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

Use the [advanced Component Editor (VLC)](Component-Editor-(VCL)) to easily create your SVG Icons, loading from files or settings SVGText property:

![https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/ComponentEditor.jpg](https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/ComponentEditor.jpg)

Resize Icons at any pixel size settings Size (or Width and Height) of the ImageList.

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

## Installation

Clone repository, open Package Group "SVGIconImageGroupPackages.groupproj" of your Delphi version located in: SVGIconImageList\Packages\DXXX.

Build RunTime package: SVGIconImageList_DXXX

Install DesignTime package: dclSVGIconImageList_DXXX

## License

Licensed under the [Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0), (the "License")

## Contributors

Any contribution is welcome!
