```
string pattern = @"<img.*?src=""(?<url>.*?)"".*?>";
//pattern = "<a.*?href=\"(?<url>.*?)\".*?title=\"testing\\.xlsx\".*?>";
Regex rx = new Regex(pattern);
foreach(Match m in rx.Matches(input))
{
	Console.WriteLine("Tag: " + m.Value);
	Console.WriteLine("URL: " + m.Groups["url"].Value);
	Console.WriteLine();
}

//replace img
pattern = "<img.*?alt=\".*?\\.xls\" border=\"0\" />";
rgx = new Regex(pattern);
strBody = rgx.Replace(strBody, "<img src=\"/_layouts/15/images/xls.png\" border=\"0\"/>");

```