# Usage of the VCL component

## Define component at design-time

The SVGIconImageList component is very easy to use.

Before using it, collect the SVG Icons that you want to import into your applications.

Drop the component into your Form or Datamodule, and define the size of the Icons in pixel (and optionally the Opacity value). 

Then use [The Advanced Component Editor](Component-Editor-(VCL)) to load your icons from files and fill the ImageList.

Notice that if you set True to StoreAsText, then the Icons are stored into dfm with SVGText instead of a Binary value of Images, so it's more easy to check the changes into the source of the Form/Datamodule:

```pascal
 object SVGIconImageList: TSVGIconImageList
    SVGIconItems = <
      item
        IconName = 'businessman'
        SVGText = 
          '<svg version="1" xmlns="http://www.w3.org/2000/svg" viewBox="0 0' +
          ' 48 48" enable-background="new 0 0 48 48">'#13#10'    <polygon fill="#' +
          'FF9800" points="24,37 19,31 19,25 29,25 29,31"/>'#13#10'    <g fill="#' +
          'FFA726">'#13#10'        <circle cx="33" cy="19" r="2"/>'#13#10'        <circ' +
          'le cx="15" cy="19" r="2"/>'#13#10'    </g>'#13#10'    <path fill="#FFB74D" d' +
          '="M33,13c0-7.6-18-5-18,0c0,1.1,0,5.9,0,7c0,5,4,9,9,9s9-4,9-9C33,' +
          '18.9,33,14.1,33,13z"/>'#13#10'    <path fill="#424242" d="M24,4c-6.1,0' +
          '-10,4.9-10,11c0,0.8,0,2.3,0,2.3l2,1.7v-5l12-4l4,4v5l2-1.7c0,0,0-' +
          '1.5,0-2.3c0-4-1-8-6-9l-1-2 H24z"/>'#13#10'    <g fill="#784719">'#13#10'    ' +
          '    <circle cx="28" cy="19" r="1"/>'#13#10'        <circle cx="20" cy=' +
          '"19" r="1"/>'#13#10'    </g>'#13#10'    <polygon fill="#fff" points="24,43 1' +
          '9,31 24,32 29,31"/>'#13#10'    <polygon fill="#D32F2F" points="23,35 2' +
          '2.3,39.5 24,43.5 25.7,39.5 25,35 26,34 24,32 22,34"/>'#13#10'    <path' +
          ' fill="#546E7A" d="M29,31L29,31l-5,12l-5-12c0,0-11,2-11,13h32C40' +
          ',33,29,31,29,31z"/>'#13#10'</svg>'#13#10
      end
      item
        IconName = 'businesswoman'
        SVGText =
          '<svg version="1" xmlns="http://www.w3.org/2000/svg" viewBox="0 0' +
          ' 48 48" enable-background="new 0 0 48 48">'#13#10'    <rect x="16" y="' +
          '15" fill="#BF360C" width="16" height="18"/>'#13#10'    <path fill="#78' +
          '909C" d="M40,44H8c0-11,11-13,11-13h10C29,31,40,33,40,44z"/>'#13#10'   ' +
          ' <path fill="#FF9800" d="M24,37c-2.2,0-5-6-5-6v-6h10v6C29,31,26.' +
          '2,37,24,37z"/>'#13#10'    <path fill="#FFB74D" d="M33,14c0-7.6-18-5-18' +
          ',0c0,1.1,0,5.9,0,7c0,5,4,9,9,9s9-4,9-9C33,19.9,33,15.1,33,14z"/>' +
          #13#10'    <path fill="#FF5722" d="M24,4C17.9,4,9,7.4,9,27.3l7,4.7V19' +
          'l12-7l4,5v15l7-6c0-4-0.7-20-11-20l-1-2H24z"/>'#13#10'    <path fill="#' +
          'FFB74D" d="M24,38c-4.4,0-5-7-5-7s2.5,4,5,4s5-4,5-4S28.4,38,24,38' +
          'z"/>'#13#10'    <circle fill="#784719" cx="28" cy="21" r="1"/>'#13#10'    <c' +
          'ircle fill="#784719" cx="20" cy="21" r="1"/>'#13#10'</svg>'#13#10
      end
    Width = 32
    Height = 32
    Size = 32
    StoreAsText = True
    Left = 384
    Top = 432
    Images = {}
```
In the [Demo](Demo-(VCL)) supplied you can see the features in action...

Discover the [component properties and methods here](Overview-(VCL))