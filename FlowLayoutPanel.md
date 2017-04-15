## Group generation

    GenerateGroups(object DataSource, params GroupDataDescriptor[] Groups)

GroupDataDescriptor helps the generator to recognize the created group:

    GroupDataDescriptor(string CaptionText, params FieldDataDescriptor[] Fields)

Each group has a caption text and array of fields that will be used for generating data-bound controls.

After executing _GenerateGroups_ method, the FlowLayoutPanel will contain [HeaderTableLayoutPanel](../wiki/HeaderTableLayoutPanel) for each group in _Groups_ parameter. Each created _TableLayoutPanel_ will contain data-bound controls depending on the _Fields_ parameter.