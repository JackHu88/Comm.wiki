# Read data from Excle sheet in sharepoint online 
```
using (ClientContext context = new ClientContext("https://XXX.sharepoint.com"))
            {
                SecureString securepassWord = new SecureString();
                foreach (char c in password.ToCharArray())
                {
                    securepassWord.AppendChar(c);
                }
                context.Credentials = new SharePointOnlineCredentials(account, securepassWord);

                Microsoft.SharePoint.Client.File file = context.Web.GetFileByServerRelativeUrl("/Shared%20Documents/MASTER%20CUSTOMER%20LIST%20LICENSE%20APAC.xlsx");
                ListItem listItem = file.ListItemAllFields;
                ClientResult<System.IO.Stream> data = file.OpenBinaryStream();
                context.Load(file);
                context.Load(listItem);
                context.ExecuteQuery();

                string modified = listItem["Modified"].ToString();


                using (var p = new ExcelPackage())
                {

                    using (MemoryStream mStream = new MemoryStream())
                    {
                        if (data != null)
                        {
                            data.Value.CopyTo(mStream);
                            p.Load(mStream);

                            var ws = p.Workbook.Worksheets["APAC approved"];
                            if (ws != null)
                            {
                                int rowIndex = 3;
                                while (true)
                                {
                                    string Name = ws.Cells[rowIndex, 1].Value == null ? null : ws.Cells[rowIndex, 1].Value.ToString().Trim();
                                    string Country = ws.Cells[rowIndex, 2].Value == null ? null : ws.Cells[rowIndex, 2].Value.ToString().Trim();
                                    string DistorUser = ws.Cells[rowIndex, 3].Value == null ? null : ws.Cells[rowIndex, 3].Value.ToString().Trim();
                                    string DistributorName  = ws.Cells[rowIndex, 4].Value == null ? null : ws.Cells[rowIndex, 4].Value.ToString().Trim();
                                    string Approved = ws.Cells[rowIndex, 5].Value == null ? null : ws.Cells[rowIndex, 5].Value.ToString().Trim();
                                    if (string.IsNullOrEmpty(Name) && string.IsNullOrEmpty(Country) && string.IsNullOrEmpty(DistorUser))
                                    {
                                        break;
                                    }

                                    rowIndex++;
                                }

                            }

                        }
                    }
                }
                

            }
```