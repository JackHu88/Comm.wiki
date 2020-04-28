### Convert Word File to PDF Using WordToPDF.dll in C#

https://www.c-sharpcorner.com/UploadFile/698727/convert-word-file-to-pdf-using-C-Sharp/ 

```
Word2Pdf objWorPdf = new Word2Pdf();  
string backfolder1 = "D:\\WOrdToPDF\\";  
string strFileName = "TestFile.docx";  
object FromLocation = backfolder1 + "\\" + strFileName;  
string FileExtension = Path.GetExtension(strFileName);  
string ChangeExtension = strFileName.Replace(FileExtension, ".pdf");  
if (FileExtension == ".doc" || FileExtension == ".docx")  
{  
     object ToLocation = backfolder1 + "\\" + ChangeExtension;  
     objWorPdf.InputLocation = FromLocation;  
     objWorPdf.OutputLocation = ToLocation;  
     objWorPdf.Word2PdfCOnversion();  
} 
```
