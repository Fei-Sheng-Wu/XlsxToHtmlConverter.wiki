# Start

Only one line to convert xlsx file to html string.

```c#
string html = XlsxToHtmlConverter.Converter.ConvertXlsx(xlsxFileName);
```

Or if xlsx file data is in the stream, convert the stream.

```c#
string html = XlsxToHtmlConverter.Converter.ConvertXlsx(xlsxFileStream);
```

# Basic

After you get the html string, you can save it to your file.

```c#
string html = XlsxToHtmlConverter.Converter.ConvertXlsx(xlsxFileName);
File.WriteAllText(htmlFileName, html);
```

# Advanced

You can even set your custom converter config.

```c#
XlsxToHtmlConverter.ConverterConfig config = new XlsxToHtmlConverter.ConverterConfig()
{
    PageTitle = "My Title",
    PresetStyles = "body { background-color: skyblue; } table { width: 100%; }",
    IsConvertStyles = true,
    IsConvertSizes = false
}

string html = XlsxToHtmlConverter.Converter.ConvertXlsx(xlsxFileName, config);
File.WriteAllText(htmlFileName, html);
```

And you can get the default converter config like this.

```c#
XlsxToHtmlConverter.ConverterConfig config = XlsxToHtmlConverter.ConverterConfig.DefaultSettings;
```