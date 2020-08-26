# Choice of SVG Factories (Direct 2D or GDI+)

SVGIconImageList provides two alternative ways of parsing and displaying SVG files:

1. A Pascal engine (TSVG) based on the work of [Martin Walter](http://www.mwcs.de/), fixed and enhanced, which uses **GDI+**.

2. Using native [Windows SVG support](https://docs.microsoft.com/en-us/windows/win32/direct2d/svg-support) which is based on **Direct2D**.  This is only available in Windows 10 with the Creators Update.

**Third-party SVG libraries** can also be used by creating a new implementation of the ISVG interface in file SVGInterfaces.pas.

## Comparison of the two factories

### Support for SVG elements and presentation attributes

You can see the supported SVG elements and attributes supported by Direct2D [here](https://docs.microsoft.com/en-us/windows/win32/direct2d/svg-support).  The most notable ommission are:
- the **text element**.  You can work around this by [converting the text elements in your SVGs to paths](https://www.youtube.com/watch?v=_01Jdvr7eXI) using software such [Inkscape](https://www.youtube.com/watch?v=_01Jdvr7eXI).
- **style sheets** and the **class** attribute: see https://docs.microsoft.com/en-us/windows/win32/direct2d/svg-support.

TSVG supports pretty much the same elements and attributes as Direct2D with one or two exceptions and it supports the text, textpath, style sheets and class elements.  A lot a effort has been invested in improving the TSVG fidelity and accuracy in parsing and rendering SVG files, but it may not yet be at the same level as the Direct2D one.

## Performance

For small SVG files that you typically find in user interfaces there is not much difference betweent the two and either of them should be adequate.  But for handling large and complex SVG files such as the cowboy.svg in the Demo\svg_examples directory (367 KBs), Direct2D has a clear edge.  Direct2D can optionally use GPU support (see below), which might help when you deal with large SVG files.

## Default SVG factory

Currently and if you take no action the Direct2D SVG factory is preferred over TSVG and TSVG is used when SVG Windows support is not available.

## Specifying an SVG factory

You can override the default by calling SetGlobalSVGFactory at the initialization section of any unit.  For example to always use the TSVG based factory you use the statement bellow:

```pascal
  SetGlobalSVGFactory(GetPasSVGFactory);
```

## Conditional Defines

In SVGIconImageList.inc under the Source directory you will find following conditional defines:
```pascal
{$DEFINE PreferNativeSvgSupport}
{.$DEFINE GPUSupport}
```

If you undefine PreferNativeSvgSupport and you do not call SetGlobalSVGFactory the TSVG factory will always be used.

GPUSupport only applies to the Direct2D factory.  Is it is defined Direct2D will be using the GPU if possible. The reason is undefined by default is that with some slow GPUs it may reduce performance.
