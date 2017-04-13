SelectItemForm is a dialogue form with automatically creation ability for selection an item from IEnumerable or DataTable. Also, dialogue has ability to search items by criteria.

![SelectItemForm](https://github.com/CanadianBeaver/DataViewExtenders/blob/master/Media/wiki_img_03.png)

## Using the SelectItemForm

    var result = new TypedDataTable()
    result.LoadData();
    using (var form = SelectItemForm.CreateFormWithoutColumns(result, "History"))
    {
        form.viewGrid.AddTextColumn(result.StatusColumn.ColumnName, "Number");
        var statusColumn = form.viewGrid.AddTextColumn(result.StatusColumn.ColumnName, "Status");
        form.viewGrid.AddTextColumn(result.StatusTextColumn.ColumnName, "Text");
        form.viewGrid.AddTextColumn(result.EditedTimeColumn.ColumnName, "Date").SetDateTimeWithSecondsStyle();
        form.viewGrid.CellFormatting += delegate(object sender, DataGridViewCellFormattingEventArgs e)
        {
          if (e.ColumnIndex == statusColumn.Index)
          {
              e.Value = GetStatusString();
          }
        };
        form.ShowDialog(); 
    }


In additional, SelectItemForm provides methods for setting text on Header and Footer:

    public void SetHeaderText(string Text)

    public void SetFooterText(string Text)

## The static methods

The main static method for selecting an item from IEnumerable: 

    public static T GetSelectedRow<T>(
                        string Text, string HeaderText, 
                        IEnumerable<T> DataSource, T SelectedRow, 
                        params SelectItemForm.ColumnDefinition[] Columns)

The main static method for selecting DataRow from typed or untyped DataTable: 

    public static T GetSelectedRow<T>(
                        DataTable DataSource, T SelectedRow, 
                        params SelectItemForm.ColumnDefinition[] Columns) 
                    where T : DataRow

The main static method for selecting untyped DataRow from any DataSource: 

    public static DataRow GetSelectedRow(
                              object DataSource, 
                              string ValueMember = null, 
                              string DisplayMember = null, 
                              object SelectedValue = null, 
                              bool AutoGenerateColumns = false)

The main static method for showing data from any DataSource: 

    public static DialogResult
                      ShowData(
                          object DataSource, 
                          string Text, string HeaderText, 
                          params SelectItemForm.ColumnDefinition[] Columns)

