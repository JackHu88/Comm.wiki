### SharePoint Online Credentials
```
using (ClientContext clientContext = new ClientContext("https://yoursite.sharepoint.com/"))
{
    SecureString passWord = new SecureString();
    foreach (char c in "yourpassword".ToCharArray()) passWord.AppendChar(c);
    clientContext.Credentials = new SharePointOnlineCredentials("loginname@yoursite.onmicrosoft.com", passWord);
    Web web = clientContext.Web;
    clientContext.Load(web);
    clientContext.ExecuteQuery();
} 
```

### SharePoint On-Promise Credentials
```
using (ClientContext context = new ClientContext(siteUrl))
{
    SecureString securepassWord = new SecureString();
    foreach (char c in password.ToCharArray())
    {
        securepassWord.AppendChar(c);
    }
    NetworkCredential myCredential = new NetworkCredential(account, securepassWord);
    context.Credentials = myCredential;
    Web web = clientContext.Web;
    clientContext.Load(web);
    clientContext.ExecuteQuery();
} 
```

### Get File by BYTE
```
byte[] byData = null;
try
{
    FileInformation f = Microsoft.SharePoint.Client.File.OpenBinaryDirect(context, fileUrl);
    context.ExecuteQuery();
    using (Stream stream = f.Stream)
    using (var streamReader = new MemoryStream())
    {
        stream.CopyTo(streamReader);
        byData = streamReader.ToArray();
   }
}
catch (Exception ex)
{
   Console.WriteLine(ex.Message);
}
```

### AuthenticationManager DownloadFile
```
AuthenticationManager authManager = new AuthenticationManager();
using (var context = authManager.GetAppOnlyAuthenticatedContext(SiteUrl, ClientId, ClientSecret))
{
    //
    byte[] byData;
    string fileUrl = "/sites/IT/Shared Documents/Test.docx";
    var path = "C:\\Test.docx";
    Microsoft.SharePoint.Client.File file = context.Web.GetFileByServerRelativeUrl(fileUrl);
    var clientResultStream = file.OpenBinaryStream();
    context.ExecuteQuery();
    var stream = clientResultStream.Value;

    /*FileInformation f = Microsoft.SharePoint.Client.File.OpenBinaryDirect(context, fileUrl);
    context.ExecuteQuery();
    using (Stream stream = f.Stream)*/
    using (var streamReader = new MemoryStream())
    {
        stream.CopyTo(streamReader);
        byData = streamReader.ToArray();

        if (System.IO.File.Exists(path))
        {
            System.IO.File.Delete(path);
        }

        FileStream fs = new FileStream(path, FileMode.CreateNew);
        BinaryWriter bw = new BinaryWriter(fs);
        bw.Write(byData, 0, byData.Length);
        bw.Close();
        fs.Close();
    }
}
```

### Add Attachment
```
ClientContext context = new ClientContext("http://sp2013");
List list = context.Web.Lists.GetByTitle("Test");
context.Load(list);
context.ExecuteQuery();

var item = list.AddItem(new ListItemCreationInformation());
item["Title"] = DateTime.Now.ToString("yyyy-MM-dd HH:mm");
item.Update();
context.ExecuteQuery();

string fileName = "attachment.png";
string base64Str = "data:image/png;base64,iVBORw0KGgoABJRU5ErkJggg==";
var attInfo = new AttachmentCreationInformation();
attInfo.FileName = fileName;          
byte[] arr;
string convert = base64Str.Split(new string[] { ";base64," }, StringSplitOptions.None)[1];
arr = Convert.FromBase64String(convert);
attInfo.ContentStream = new MemoryStream(arr);

var att = item.AttachmentFiles.Add(attInfo);
context.Load(att);
context.ExecuteQuery();
Console.WriteLine(att.ServerRelativeUrl);

//byte[] filecontent= (byte[])reader[0];
```

### Check Folder
```
 public bool FolderExists(string library, string name) {

        using (var ctx = new ClientContext("http://sp2013")) {

            List sharedDocs = ctx.Web.Lists.GetByTitle(library);

            var query = ctx.LoadQuery(sharedDocs.RootFolder.Folders.Where(fd => fd.Name == name));

            ctx.ExecuteQuery();

            Folder f = query.SingleOrDefault();

            return f != null;

        }

    }

```

### Set Lookup field
```
var categorySet = Categories.Split(';');
List<FieldLookupValue> branchLookupValueList = new List<FieldLookupValue>();
List<Categorie> _list = new List<Categorie>();
_list = listCategories.Where(a => categorySet.Contains(a.Title)).ToList();
foreach (var item in _list)
{
    FieldLookupValue LookupColBranch = new FieldLookupValue();
    LookupColBranch.LookupId = Convert.ToInt32(item.ID);
    branchLookupValueList.Add(LookupColBranch);
}
if (branchLookupValueList.Count > 0)
{
    listItem["Categories"] = branchLookupValueList;
}
```

### Add Multiple User
```
List<FieldUserValue> reviewers = new List<FieldUserValue>();
FieldUserValue userVal = FieldUserValue.FromUser(loginName);
reviewers.Add(userVal);
if (reviewers.Count > 0)
	item["Reviewer"] = reviewers;

string[] arrReviewers = null;
arrReviewers = strReviewers.Split(';');
var Users = UserList.Where(s => arrReviewers.Contains(s.Name)).ToList();
```

### Create file
```
byte[] filecontent = testItem.filecontent;
string fileName = testItem.filename;
Folder folder = list.RootFolder;
FileCreationInformation fileCreate = new FileCreationInformation();
fileCreate.Content = filecontent;
string strUrl=web.Url+ "/Shared%20Documents/" + fileName;
fileCreate.Url = strUrl;
folder.Files.Add(fileCreate);
web.Update();
context.ExecuteQuery();
```

### Create List
```
ListCreationInformation creationInfo = new ListCreationInformation();
creationInfo = new ListCreationInformation();
creationInfo.Title = "TestList";
creationInfo.TemplateType = (int)ListTemplateType.GenericList;
listTeam = web.Lists.Add(creationInfo);
listTeam.Description = "New Description";
listTeam.EnableVersioning = true;
listTeam.ContentTypesEnabled = true;
listTeam.Update();

```
### Create Field
```
Field field = null;
field = context.CastTo<Field>(listTeam.Fields.GetByTitle("Title"));
field.Title = "Subject";
field.Update();
field = listTeam.Fields.AddFieldAsXml("<Field DisplayName=\"F_Body\" Type=\"Note\" RestrictedMode=\"TRUE\" RichText=\"TRUE\" RichTextMode=\"FullHtml\" RowOrdinal=\"0\" Required=\"FALSE\" EnforceUniqueValues=\"FALSE\" Indexed=\"FALSE\" NumLines=\"6\" IsolateStyles=\"TRUE\" AppendOnly=\"FALSE\" />",
                                                    true,
                                                    AddFieldOptions.DefaultValue);
field.Title = "Body";
field.UpdateAndPushChanges(true);
field = listTeam.Fields.AddFieldAsXml("<Field DisplayName='F_CreateDate' Type='DateTime' />",
                                                               true,
                                                               AddFieldOptions.DefaultValue);
FieldDateTime fldTime = context.CastTo<FieldDateTime>(field);
fldTime.Update();
field = listTeam.Fields.AddFieldAsXml("<Field DisplayName='Reviewer' Type='User' />",
                                           true,
                                           AddFieldOptions.DefaultValue);
FieldUser fldUser = context.CastTo<FieldUser>(field);
fldUser.AllowMultipleValues = true;
fldUser.Update();
field = listTeam.Fields.AddFieldAsXml("<Field DisplayName='F_Status' Type='Choice' />",
                                           true,
                                           AddFieldOptions.DefaultValue);
field.Title = "Status";
FieldChoice fldChoice = context.CastTo<FieldChoice>(field);
fldChoice.Update();
Field fieldLookup = null;
fieldLookup = listTeam.Fields.AddFieldAsXml("<Field DisplayName='Milestones' Type='Lookup' />", true, AddFieldOptions.DefaultValue);
FieldLookup fldLookup = context.CastTo<FieldLookup>(fieldLookup);
fldLookup.LookupList = listMilestones.Id.ToString();
fldLookup.LookupField = "Title";
fldLookup.Update();
field = listTeam.Fields.AddFieldAsXml("<Field DisplayName=\"Comments\" Type=\"Note\" RestrictedMode=\"TRUE\" RichText=\"TRUE\" RichTextMode=\"FullHtml\" RowOrdinal=\"0\" Required=\"FALSE\" EnforceUniqueValues=\"FALSE\" Indexed=\"FALSE\" NumLines=\"6\" IsolateStyles=\"TRUE\" AppendOnly=\"TRUE\" />",
                                                    true,
                                                    AddFieldOptions.DefaultValue);
field.UpdateAndPushChanges(true);
```

### Update Content Type
```
var ctypes = listTeam.ContentTypes;
context.Load(ctypes, ctys => ctys.Include(c => c.FieldLinks, c => c.Id, c => c.Name));
context.ExecuteQuery();
string GUID = "";
foreach (var item in ctypes)
{
    if (item.Name == "Item")
        GUID = item.Id.ToString();
}
var contentType = ctypes.GetById(GUID);

context.Load(contentType, ct => ct.FieldLinks);
context.ExecuteQuery();

var fields = contentType.FieldLinks;
foreach (var fld in fields)
{
    if (fld.Name != "Title" && fld.Name != "DocType" && fld.Name != "Categories")
    { fld.Hidden = true; }
}

contentType.FieldLinks.Reorder(new string[] {"Categories", "Comments", "Created", "DocType","Modified","Reviewer", "Title" });

contentType.Update(false);
context.ExecuteQuery();
```

### Create List View
```
ViewCollection viewCollection = list.Views;
ViewCreationInformation createView = new ViewCreationInformation();
Microsoft.SharePoint.Client.View view = null;
string query = "";

//By Priority
query = @"<OrderBy><FieldRef Name='AIPriority' Ascending='False' /></OrderBy>
            <GroupBy Collapse=""TRUE""> <FieldRef Name=""AIPriority"" Ascending=""True""/> </GroupBy>
            <Where><IsNotNull><FieldRef Name='Priority' /></IsNotNull></Where>";
createView = new ViewCreationInformation();
createView.Title = "By Priority";
//createView.SetAsDefaultView = true;
createView.ViewFields = new string[] { "Attachments", "Created", "Title" };
view = viewCollection.Add(createView);
view.MobileView = false;
view.MobileDefaultView = true;
view.ViewQuery = query;
view.Update();

//Assigned to Me
query = @"<OrderBy><FieldRef Name='Created' Ascending='False' /></OrderBy>
                <Where><Eq><FieldRef Name='Reviewer' /><Value Type='User'>[Me]</Value></Eq></Where>";
createView = new ViewCreationInformation();
createView.Title = "Assigned to Me";
//createView.SetAsDefaultView = true;
createView.ViewFields = new string[] { "Attachments", "Title", "DocType", "Categories" };
view = viewCollection.Add(createView);
view.MobileView = false;
view.MobileDefaultView = true;
view.ViewQuery = query;
view.Update();
```

### Update Quick Launch
```
NavigationNodeCollection quickluanch = null;
quickluanch = web.Navigation.QuickLaunch;
context.Load(quickluanch);
context.ExecuteQuery();
for (int i = quickluanch.Count - 1; i >= 0; i--)
{
    quickluanch[i].DeleteObject();
}
NavigationNodeCreationInformation createQuick = new NavigationNodeCreationInformation();
//Head
createQuick.Title = "Home";
createQuick.AsLastNode = true;
createQuick.Url = "SitePages/Home.aspx";
quickluanch.Add(createQuick);

NavigationNode nodeLeader = quickluanch.Where(q => q.Title == "Home").SingleOrDefault();
//Link
createQuick.Title = "Link";
createQuick.AsLastNode = true;
createQuick.Url = "Lists/Link/AllItems.aspx";
nodeLeader.Children.Add(createQuick);
context.ExecuteQuery();
```

### Stop inherit list item permission
```
SP.Group group = web.SiteGroups.GetByName(siteName + " Owners");
foreach (User user in Users)
{
    group.Users.AddUser(user);
}
group.Update();
context.Load(groupOwner, g => g.Id);
context.ExecuteQuery();
GID = groupOwner.Id.ToString();

var web = item.ParentList.ParentWeb;
var context = web.Context;

item.BreakRoleInheritance(true, false);
item.Update();
context.Load(item, i => i.RoleAssignments);
context.ExecuteQuery();
item.RoleAssignments.Where(c => c.PrincipalId.ToString() != GID).ToList().ForEach(ra => ra.DeleteObject());

var collRoleDefinitionBinding = new RoleDefinitionBindingCollection(context);
var contributerDefinition = web.RoleDefinitions.GetByType(RoleType.Contributor);
collRoleDefinitionBinding.Add(contributerDefinition);
List<FieldUserValue> reviewers = new List<FieldUserValue>();
try
{
    var user = web.EnsureUser(loginName);
    item.RoleAssignments.Add(user, collRoleDefinitionBinding);

    FieldUserValue userVal = FieldUserValue.FromUser(loginName);
    reviewers.Add(userVal);
}
catch (Exception err)
{
    Error("Add Reviwer Error:", err);
}
if (reviewers.Count > 0)
    item["Reviewer"] = reviewers;
item.Update();
context.ExecuteQuery();
```

### Item Collection Position
```

 List list = context.Web.Lists.GetByTitle("Employee");
                ListItemCollectionPosition itemPosition = null;
                while (true)
                {
                    CamlQuery camlQuery = new CamlQuery();
                    camlQuery.ListItemCollectionPosition = itemPosition;
                    camlQuery.ViewXml = "<View><ViewFields><FieldRef Name='ID'/><FieldRef Name='Title'/><FieldRef Name='Employee_Number'/><FieldRef Name='Employee_Name_LL'/></ViewFields><RowLimit>2201</RowLimit></View>";
                    ListItemCollection listItems = list.GetItems(camlQuery);
                    context.Load(listItems);
                    context.ExecuteQuery();
                    itemPosition = listItems.ListItemCollectionPosition;
                    foreach (ListItem listItem in listItems)
                    {
                        Console.WriteLine("Item Title: {0} Item Key: {1} CRM ID: {2}", listItem["ID"], listItem["Employee_Number"], listItem["Employee_Name_LL"]);
                    }
                    if (itemPosition == null)
                    {
                        break; // TODO: might not be correct. Was : Exit While
                    }
                    Console.WriteLine(itemPosition.PagingInfo);
                    Console.WriteLine();
                }
```