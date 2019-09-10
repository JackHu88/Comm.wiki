https://docs.microsoft.com/en-us/sharepoint/dev/solution-guidance/security-apponly-azureacs
https://social.technet.microsoft.com/wiki/contents/articles/31338.sharepoint-online-using-app-only-policy-to-create-site-collection-in-sharepoint-online.aspx

# TokenHelper

```
<configuration>
    <startup> 
        <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.5" />
    </startup>
  <appSettings>
    <add key="ClientId" value="xxxx" />
    <add key="ClientSecret" value="xxx" />
    <add key="Realm" value="xxxxx" />
  </appSettings>
</configuration>
```
```
using Microsoft.SharePoint.Client;
using Microsoft.Online.SharePoint.TenantAdministration;

var siteUri= new Uri("https://yourtenant.sharepoint.com");
try { 
                var accessToken = TokenHelper.GetAppOnlyAccessToken(TokenHelper.SharePointPrincipal, siteUri.Authority, null).AccessToken;

                using (var ctx = TokenHelper.GetClientContextWithAccessToken(siteUri.ToString(), accessToken))
                {
                    Web web = ctx.Web;
                    User user = web.CurrentUser;
                    ctx.Load(web);
                    ctx.Load(user);
                    ctx.ExecuteQuery();
                    Console.WriteLine(web.Title);
                    Console.WriteLine(user.LoginName);
                    Console.ReadLine();

                }
            }
            catch (Exception ex)
            {
                Console.WriteLine(ex.Message);
            }


```

# SharePointPnPCoreOnline
https://gist.github.com/vman/37bab1e1d700be238011f1de23a3e275

https://www.ktskumar.com/2016/05/authenticate-sharepoint-using-pnp-authentication-manager/

https://docs.microsoft.com/en-us/sharepoint/dev/solution-guidance/security-apponly-azureacs

```
using OfficeDevPnP.Core;

var ctx = authManager.GetAppOnlyAuthenticatedContext("https://yourtenant.sharepoint.com, ClientId, ClientSecret);


            Web web = ctx.Web;
            User user = web.CurrentUser;
            ctx.Load(web);
            ctx.Load(user);
            ctx.ExecuteQuery();
            Console.WriteLine(web.Title);
            Console.WriteLine(user.LoginName);
            Console.ReadLine();
```


