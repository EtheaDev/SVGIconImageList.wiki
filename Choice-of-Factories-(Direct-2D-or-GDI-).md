# Choice of SVG Factories (Direct2D, Delphi or Cairo)

SVGIconImageList provides three alternative ways of parsing and displaying SVG files:

1. A native Delphi engine (TSVG) based on the work of [Martin Walter](http://www.mwcs.de/), fixed and enhanced, which uses **GDI+**.

2. A wrapper for [Cairo](https://cairosvg.org/) SVG Engine (thank's to Lübbe Onken)

3. Then, it's possibile to "prefer" a native [Windows SVG support](https://docs.microsoft.com/en-us/windows/win32/direct2d/svg-support) which is based on **Direct2D**, written by Kiriakos Vlahos (pyscripter). This is only available in Windows 10 with the Creators Update: if not present the library uses one of the first two choice (TSVG or Cairo).

**Third-party SVG libraries** can also be used by creating a new implementation of the ISVG interface in file SVGInterfaces.pas.

## Comparison of the three factories

### Support for SVG elements and presentation attributes

You can see the supported SVG elements and attributes supported by Direct2D [here](https://docs.microsoft.com/en-us/windows/win32/direct2d/svg-support).  The most notable ommission are:
- the **text element**.  You can work around this by [converting the text elements in your SVGs to paths](https://www.youtube.com/watch?v=_01Jdvr7eXI) using software such [Inkscape](https://www.youtube.com/watch?v=_01Jdvr7eXI).
- **style sheets** and the **class** attribute: see https://docs.microsoft.com/en-us/windows/win32/direct2d/svg-support.

TSVG supports pretty much the same elements and attributes as Direct2D with one or two exceptions and it supports the text, textpath, style sheets and class elements.  A lot a effort has been invested in improving the TSVG fidelity and accuracy in parsing and rendering SVG files, but it may not yet be at the same level as the Direct2D one.

## Performance

This table shows the performance of the three rendering engines tested with SVGExplorer, using a significant amount of icons from different sets, rendered at 32x32 pixels.

Count | Icon set        |    TSVG |     D2D |   Cairo | TSVG |  D2D | Cairo |
  --: | :--             |     --: |     --: |     --: |  --: |  --: |   --: |
 997  | Font-Awesome    |  1219ms |  1093ms |  2250ms | 111% | 100% |  205% |
 655  | Papirus         |   812ms |  1078ms |  3594ms | 100% | 132% |  442% |
5366  | Material-Design |  5953ms |  8922ms |  9156ms | 100% | 149% |  153% |

As you can see, the three engines perform differently depending on the icons and their complexity, but the native TSVG implementation is the best implementation, thank's to many performances changes to pascal code!

But for handling large and complex SVG files such as the cowboy.svg in the Demo\svg_examples directory (367 KBs), Direct2D or Cairo has a clear edge. Direct2D can optionally use GPU support (see below), which might help when you deal with large SVG files.

## Default SVG factory

Currently and if you take no action the Direct2D SVG factory is preferred over TSVG and TSVG is used when SVG Windows support is not available.

## Specifying an SVG factory

You can override the default by calling SetGlobalSVGFactory at the initialization section of any unit. For example to always use the TSVG based factory you use the statement bellow:

```pascal
  SetGlobalSVGFactory(GetPasSVGFactory);
```

## Conditional Defines

In SVGIconImageList.inc under the Source directory you will find following conditional defines:

```pascal
//Prefer Engine Direct2D by Kiriakos Vlahos
//if supported by Windows Platform (from Windows Creators update)
{$DEFINE PreferNativeSvgSupport}
{.$DEFINE GPUSupport}

//if PreferNativeSvgSupport not active or not available:
//use Delphi Engine TSVG by Martin Walter (included into SVG folder)
{$DEFINE Delphi_SVGEngine}
//or use Engine Cairo wrapper (included by Lübbe Onken in Cairo folder)
{.$DEFINE Cairo_SVGEngine}
```

If you undefine PreferNativeSvgSupport and you do not call SetGlobalSVGFactory the TSVG or Cairo factory will always be used.

GPUSupport only applies to the Direct2D factory.  Is it is defined Direct2D will be using the GPU if possible. The reason is undefined by default is that with some slow GPUs it may reduce performance.