# Start

Only one line to convert xlsx file to html string.

```c#
string html = XlsxToHtmlConverter.Converter.ConvertXlsx(xlsxFileName);
```

Or if xlsx file data is in the stream, convert the stream.

```c#
string html = XlsxToHtmlConverter.Converter.ConvertXlsx(xlsxFileStream);
```

After you get the html string, you can save it to your file.

```c#
string html = XlsxToHtmlConverter.Converter.ConvertXlsx(xlsxFileName);
File.WriteAllText(htmlFileName, html);
```

# Basic

You can even set your custom converter config.

```c#
XlsxToHtmlConverter.ConverterConfig config = new XlsxToHtmlConverter.ConverterConfig()
{
    PageTitle = "My Title",
    PresetStyles = "body { background-color: skyblue; } table { width: 100%; }",
    ErrorMessage = "Oh, no. It's error.",
    IsConvertStyles = true,
    IsConvertSizes = false,
    IsConvertPicture = true,
    IsConvertHiddenSheet = false
}

string html = XlsxToHtmlConverter.Converter.ConvertXlsx(xlsxFileName, config);
File.WriteAllText(htmlFileName, html);
```

And you can get the default converter config like this.

```c#
XlsxToHtmlConverter.ConverterConfig config = XlsxToHtmlConverter.ConverterConfig.DefaultSettings;
```

Or if you just want to set custom html webpage title.

```c#
string html = XlsxToHtmlConverter.Converter.ConvertXlsx(xlsxFileName, "Webpage Page Title");
File.WriteAllText(htmlFileName, html);
```

# Advanced

And you can convert file with progress callback event.

```c#
EventHandler<XlsxToHtmlConverter.ConverterProgressCallbackEventArgs> converterProgressCallbackEvent = null;
converterProgressCallbackEvent += ConverterProgressCallback;

string html = XlsxToHtmlConverter.Converter.ConvertXlsx(xlsxFileName, converterProgressCallbackEvent);
```

And in event, you can get current progress.

```c#
private static void ConverterProgressCallback(object sender, ConverterProgressCallbackEventArgs e)
{
    Console.WriteLine("Current progress: " + e.ProgressPercent + "%");
}
```

Also, you can use custom config and progress callback event together.

```c#
string html = XlsxToHtmlConverter.Converter.ConvertXlsx(xlsxFileName, config, converterProgressCallbackEvent);
```