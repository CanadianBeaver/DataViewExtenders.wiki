HeaderTableLayoutPanel is a WinForms control inherited from _TableLayoutPanel_ and provides highlighted header. This control may show the header in a number of different ways:

![HeaderTableLayoutPanel](https://github.com/CanadianBeaver/DataViewExtenders/blob/master/Media/wiki_img_02.png)

## Properties

The HeaderTableLayoutPanel implements three properties.

The _CaptionText_ property contains a text for showing. If this property is _string.Empty_ or _null_ then the header will not be shown:

    [Browsable(true), DefaultValue(null), 
     Category("Header"), Description("Header text")]
    public string CaptionText { get; set; } 

The _CaptionStyle_ property is enum of _HighlightCaptionStyle_ type. This property points a drawing style. It can be: _ForeColor_, _HighlightColor_, _HighlightStyle_, _NavisionAxaptaStyle_, _GroupBoxStyle_ (see the image above):

    [Browsable(true), DefaultValue(HighlightCaptionStyle.ForeColor), 
     Category("Header"), Description("Drawing header style")]
    public HighlightCaptionStyle CaptionStyle { get; set; }

The _HighlightCaptionStyle_ enum is defined as:

    public enum HighlightCaptionStyle
    {
      ForeColor, HighlightColor, ForeStyle, HighlightStyle, 
      NavisionAxaptaStyle, GroupBoxStyle
    }

The _CaptionLineWidth_ is a byte property that points the width of header's line (0 - the line will not be shown):

    [Browsable(true), DefaultValue((byte)2), 
     Category("Header"), Description("Width of the header line")]
    public byte CaptionLineWidth { get; set; }

### Remarks about the _CaptionLineWidth_ property

If _CaptionStyle = HighlightCaptionStyle.HighlightStyle_, then two lines with _Width = CaptionLineWidth_ will be shown, one will be above the Header and the second one will be below the header. For _CaptionStyle = HighlightCaptionStyle.GroupBoxStyle_ this property does not do anything.
