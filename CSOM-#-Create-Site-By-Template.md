```
string customTemplateName = "Test";
string siteName = "Test01";

ClientContext context = new ClientContext("http://sp2013");          
Web web = context.Web;

//Get Templates
WebTemplateCollection webTemplates = web.GetAvailableWebTemplates(1033, true);
context.Load(web, w => w.Webs, w => w.Url);
context.Load(webTemplates);
context.ExecuteQuery();

Web subWeb = web.Webs.Where(w => w.Url.ToLower() == web.Url + "/" + siteName.ToLower()).SingleOrDefault();

if (subWeb == null)
{
    //Get Custom template
    string templateId = "STS#0";               
    foreach (var template in webTemplates)
    {
        if (template.Name.Contains(customTemplateName))
        {
            templateId = template.Name;
            //{4C7E373E-50F9-4EF6-B573-23F5185A3014}#Test
            break;
        }
    }

    //Create site by custom template
    WebCreationInformation webInfo = new WebCreationInformation();
    webInfo.Title = siteName;
    webInfo.Url = siteName;
    webInfo.WebTemplate = templateId;

    subWeb = web.Webs.Add(webInfo);
    context.Load(subWeb);
    context.ExecuteQuery();
}

Console.WriteLine(subWeb.Url);
```