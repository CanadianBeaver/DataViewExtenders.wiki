SelectItemForm is a dialogue form with automatically creation ability for selection an item from IEnumerable or DataTable. Also, dialogue has ability to search items by criteria.

![SelectItemForm](https://github.com/CanadianBeaver/DataViewExtenders/blob/master/Media/wiki_img_03.png)

The main static method for selecting an item from IEnumerable: 

    public static T GetSelectedRow<T>(
                        string Text, string HeaderText, 
                        IEnumerable<T> DataSource, T SelectedRow, 
                        params SelectItemForm.ColumnDefinition[] Columns)

The main static method for selecting typed DataRow from DataTable: 

    public static T GetSelectedRow<T>(
                        DataTable DataSource, T SelectedRow, 
                        params SelectItemForm.ColumnDefinition[] Columns) 
                    where T : DataRow

The main static method for selecting untyped DataRow from DataTable: 

    public static DataRow GetSelectedRow(
                              object DataSource, 
                              string ValueMember = null, 
                              string DisplayMember = null, 
                              object SelectedValue = null, 
                              bool AutoGenerateColumns = false)

The main static method for showing data from untyped DataSource: 

    public static DialogResult
                      ShowData(
                          object DataSource, 
                          string Text, string HeaderText, 
                          params SelectItemForm.ColumnDefinition[] Columns)

In additional, SelectItemForm provides methods for setting text on Header and Footer:

    public void SetHeaderText(string Text)

    public void SetFooterText(string Text)