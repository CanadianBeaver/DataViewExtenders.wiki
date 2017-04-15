
## Column generation

    GenerateColumns(object DataSource, params ColumnDataDescriptor[] Columns)

ColumnDataDescriptor helps the generator to recognize the created column:

    ColumnDataDescriptor(string HeaderText, DataColumn Column, 
        ColumnEditorMode Mode = ColumnEditorMode.Auto,
        EditorDataStyle? Style = null, 
        float? FillWeight = null, 
        object NullValue = null, 
        bool IsReadOnly = false,
        object DataSource = null, 
        string ValueMember = null, 
        string DisplayMember = null,
        GetListBoxItemsDelegate GetListBoxItemsMethod = null,
        FormatValueDelegate FormatValueMethod = null)

## Adding read-only text and check columns

    AddTextColumn(string DataPropertyName, string HeaderText, string ToolTipText)
    AddCheckColumn(string DataPropertyName, string HeaderText, string ToolTipText)

where _DataPropertyName_ is a name of property or column name,  
_HeaderText_ is a text of colum header,  
_ToolTipText_ is a text for ToolTip on column header.

## Preparations

Following methods have been implemented for preparing the DataGridView for displaying or editing data: 

    PrepareStyleForShowingData();
    PrepareStyleForEditingData();
    PrepareStyleForShowingReportData();

## Visual styles

DataGridView can show the coloured DataRowState on his row Header

    AddDataRowStateDrawingInRowHeaders(
          Color chgColor, 
          Color insColor, 
          bool IsGradient)

where _chgColor_ is a colour for changed rows,  
_insColor_ is a colour for added rows,  
and _IsGradient_ is a flag fow drawing style. 

For example:       

    dataGrid.AddDataRowStateDrawingInRowHeaders(
        Color.FromArgb(0x99, 0xFF, 0xCC, 0x33),
        Color.FromArgb(0x99, 0xFF, 0x66, 0x00), 
        true);

![AddDataRowStateDrawingInRowHeaders](https://github.com/CanadianBeaver/DataViewExtenders/blob/master/Media/wiki_img_06.png)

In addition, there are two versions of the AddDataRowStateDrawingInRowHeaders method without parameters that use default colours.
