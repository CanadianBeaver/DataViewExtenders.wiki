This class is used for setting up parameters.

    SetMainForm(IWin32Window MainWindow)

    Images
    {
        Bitmap SelectRowImage { get; set; }  
        Bitmap ClearFieldImage { get; set; }
    }

    HeaderTableLayoutPanel
    {
        CBComponents.HeaderTableLayoutPanel.HighlightCaptionStyle CaptionStyle { get; set; }
        byte CaptionLineWidth { get; set; }
    }
