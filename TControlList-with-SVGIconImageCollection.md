# VCL TControlList with SVGIconImageCollection

Embarcadero, in 10.4.2 version, has introduced in the VCL library a new flexible and virtualized list control: **TControlList**

The idea behind this control is to offer a new modern looking VCL control offering custom UI configuration and a high performance control, which can be used with very long lists. This list represents a single selection list and all items are visually of the same height and width.

![TControlList component](https://i0.wp.com/blogs.embarcadero.com/wp-content/uploads/2021/02/vcl1042_01-2636775.png?w=750&ssl=1)

for more information read [this article...](https://blogs.embarcadero.com/two-new-vcl-controls-coming-in-rad-studio-10-4-2/)

## TControlList and SVGIconImageCollection Demo

The **TSVGIconImageCollection** component inherits from TImageCollection, so you can use it with the **TVirtualImage** component.

By placing a TVirtualImage inside a **TControlList** it is possible to use SVG icons with this new component.

![https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/ControlListDemo.png](https://github.com/EtheaDev/SVGIconImageList/blob/master/Demo/Images/ControlListDemo.png)

A simple Demo is available which shows how it works into into:

`SVGIconImageList\Demo\D10_4\SVGIconImageCollectionIntoControlList.dpr`

the demo shows how to set the image at run-time into the ControlListBeforeDrawItem event handler:

```Delphi
procedure TControlListMainForm.ControlListBeforeDrawItem(AIndex: Integer; ACanvas: TCanvas;
  ARect: TRect; AState: TOwnerDrawState);
begin
  VirtualImage1.ImageIndex := AIndex;
  Label2.Caption := SVGIconImageCollection.SVGIconItems[AIndex].Name;
  Label1.Caption := SVGIconImageCollection.SVGIconItems[AIndex].SVGText;
end;
```