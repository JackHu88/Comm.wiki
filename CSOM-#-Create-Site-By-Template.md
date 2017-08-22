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

    List list = subWeb.Lists.GetByTitle("Test");
    AddItem(context, list);
    Console.ReadLine();

}

Console.WriteLine(subWeb.Url);

static Test TableToObject(SqlDataReader reader)
        {
            Test obj = new Test
            {
                title = reader[0].ToString(),
                filename = reader[1].ToString(),
                filecontent = (byte[])reader[2],
            };
            return obj;
        }

        static List<Test> GetTest()
        {
            string connectionString = ConfigurationManager.AppSettings["SqlConnectionString"];

            string queryString = "Select * FROM [dbo].[Test]";

            List<Test> oList = new List<Test>();

            using (SqlConnection connection = new SqlConnection(connectionString))
            {
                SqlCommand command = new SqlCommand(queryString, connection);
                connection.Open();
                SqlDataReader reader = command.ExecuteReader();

                while (reader.Read())
                {
                    Notes obj = TableToObject(reader);
                    oList.Add(obj);
                }
                //JavaScriptSerializer oSerializer = new JavaScriptSerializer();
                //readerJson = oSerializer.Serialize(oList);
                reader.Close();
                connection.Close();
            }
            return oList;
        }

        static void AddItem(ClientContext context, List list){
            List<Test> testItems = GetTest();
            foreach (Test testItem in testItems)
            {

                string title= testItem.title;
                ListItem item = list.AddItem(new ListItemCreationInformation());
                item["Title"] = title;
                item.Update();
                context.Load(item, oitem => oitem.RoleAssignments);
                context.ExecuteQuery();

                //stop inherit permission for item
                item.BreakRoleInheritance(true, false);
                item.RoleAssignments.ToList().ForEach(ra => ra.DeleteObject()); 
                var collRoleDefinitionBinding = new RoleDefinitionBindingCollection(context);
                var web = list.ParentWeb;
                var contributerDefinition = web.RoleDefinitions.GetByType(RoleType.Contributor);
                collRoleDefinitionBinding.Add(contributerDefinition);                
                User member = web.EnsureUser(@"DOMAIN\\alias");
                item.RoleAssignments.Add(member, collRoleDefinitionBinding);
                context.ExecuteQuery();

                string fileName = testItem.filename;
                byte[] filecontent = testItem.filecontent;

                var attInfo1 = new AttachmentCreationInformation();
                attInfo1.ContentStream = new MemoryStream(filecontent);
                attInfo1.FileName = fileName;
                var att1 = item.AttachmentFiles.Add(attInfo1);

                context.Load(att1);
                context.ExecuteQuery();
                Console.WriteLine(att1.ServerRelativeUrl);
            }
        }
```

### Create group
```
private enum AssociatedGroup
    {
        Owners,
        Members,
        Vistors
    }

    private void CreateGroup(string title, string description, AssociatedGroup associatedGroup, Web web)
    {
        var groupCreation = new GroupCreationInformation();
        groupCreation.Title = title;
        groupCreation.Description = title;

        var group = web.SiteGroups.Add(groupCreation);

        var collRoleDefinitionBinding = new RoleDefinitionBindingCollection(SpClientContext);

        switch (associatedGroup)
        {
            case AssociatedGroup.Owners:
                web.AssociatedOwnerGroup = group;
                web.AssociatedOwnerGroup.Update();
                var adminRoleDefinition = web.RoleDefinitions.GetByType(RoleType.Administrator);
                collRoleDefinitionBinding.Add(adminRoleDefinition);
                break;

            case AssociatedGroup.Members:
                web.AssociatedMemberGroup = group;
                web.AssociatedMemberGroup.Update();
                var contributerDefinition = web.RoleDefinitions.GetByType(RoleType.Contributor);
                collRoleDefinitionBinding.Add(contributerDefinition);
                break;

            case AssociatedGroup.Vistors:
                web.AssociatedVisitorGroup = group;
                web.AssociatedVisitorGroup.Update();
                var vistorDefinition = web.RoleDefinitions.GetByType(RoleType.Reader);
                collRoleDefinitionBinding.Add(vistorDefinition);
                break;
        }

        web.RoleAssignments.Add(group, collRoleDefinitionBinding);
        group.Update();
        web.Update();

        /*User owner = web.EnsureUser(@"domainName\ownerName");
        Group group = web.SiteGroups.Add(groupCreationInfo);
        group.Owner = owner;
        group.Users.AddUser(member);
        group.Update();       
        clientContext.ExecuteQuery(); */
    }
```