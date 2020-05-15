# Start

Only one line to convert xlsx file to html string.

```c#
string html = XlsxToHtmlConverter.Converter.ConvertXlsx(xlsxFileName);
```

# Basic

After you get the html string, you can save it to your file.

```c#
string html = XlsxToHtmlConverter.Converter.ConvertXlsx(xlsxFileName);
File.WriteAllText(htmlFileName, html);
```