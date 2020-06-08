# Overview of the VCL components

## TSVGIconImageList
TSVGIconImageList is a VCL component for Delphi derived from TImageList component, that build icons using SVG (Scalable Vector Graphics) images.

![https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconImageListComponentIcon.png](https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconImageListComponentIcon.png)

The Component is available at "Ethea" page, after installing the design-time Package located in \Packages\DXXX\dclSVGIconImageList.dpk

### Properties
At component level you can define:
* Size (in pixel) of the icons or Width and Height (Width and Height can be different)
* StoreAsText: (default false) to save ImageList into dfm in binary or in SVG Text (useful for Version Control of content)
* Opacity: (from 255 to 0) to set Opacity of all Icons
* SVGIconItems: the collection of the icons (TSVGIconItems collection of TSVGIconItem).
* Scaled: (from Delphi 10.3)
* GrayScale: (default false) to apply grayscale color effect to any icon of the collection
* FixedColor: (default inherit_color) to apply a single fixed color to any icon of the collection

At SVGIconItem level you can define:
* SVGText: the text of image in SVG format
* SVGIconName (optional): a name associated to the icon (default the filename)
* GrayScale: (default false) to apply grayscale color effect to the icon
* FixedColor: (default inherit_color) to apply a single fixed color to the icon
* Images[Index]
* Names[Index]
* Count: of icons into ImageList

### Methods
**Method available for single Icon:**
* Add
* Delete (index)
* Remove (by name)
* Replace

**Multiple Icons methods:**
* LoadFromFiles
* Clear
* RecreateBitmaps

### Advanced Component Editor
At design time is very easy to build the Icons using [The Advanced Component Editor](Component-Editor-(VCL)) supplied with the component.

## TSVGIconImage
TSVGIconImage is a VCL component for Delphi derived from TGraphicControl component, that shows a single SVG icon (Scalable Vector Graphics) from the SVGIconImageList connected.

![https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconImageComponentIcon.png](https://github.com/EtheaDev/SVGIconImageList/blob/master/Packages/SVGIconImageComponentIcon.png)

### Properties

* ImageList: the connected SVGIconImageList
* ImageIndex: the index of the Image
* SVG: the TSVG object inside

Look how to use those components with the [Demo Project (VCL)](Demo-(VCL))