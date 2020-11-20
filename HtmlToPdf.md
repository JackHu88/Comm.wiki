https://www.nuget.org/packages/Select.HtmlToPdf

https://selectpdf.com/docs/Index.htm


https://github.com/hzxshark/invoice_template

https://hzxshark.github.io/invoice_template/

```
HtmlToPdf converter = new HtmlToPdf();
// set converter options
converter.Options.PdfPageSize = PdfPageSize.A4;
converter.Options.PdfPageOrientation = PdfPageOrientation.Landscape;
PdfDocument doc = converter.ConvertHtmlString(htmlString);
// save pdf document
doc.Save(@"C:\\Sample.pdf");
// close pdf document
doc.Close();
```