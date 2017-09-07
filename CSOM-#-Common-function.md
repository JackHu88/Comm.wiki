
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
