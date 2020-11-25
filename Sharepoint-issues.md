### Workflow opens blank on Sharepoint Designer 2013
1. Clear cache

   C:\Users\username\AppData\Local\Microsoft\WebsiteCache

   C:\Users\username\AppData\Roaming\Microsoft\SharePoint Designer\ProxyAssemblyCache

   C:\Users\username\AppData\Roaming\Microsoft\Web Server Extensions\Cache

2. Install the Service-Pack 1 for your version of SharePoint Designer

   https://www.microsoft.com/en-us/download/confirmation.aspx?id=42009


### Not able to open a SharePoint modern site using SharePoint Designer
```
$cred = Get-Credential
Connect-SPOService -Url https://TENANTNAME-admin.sharepoint.com -credential $cred
Set-SPOSite -Identity https://TENANTNAME.sharepoint.com/sites/SITENAME -DenyAddAndCustomizePages $false
 
# to test if it changed
$site = Get-SPOSite -Identity https://firemountain.sharepoint.com/sites/Office365Training
$site.DenyAddAndCustomizePages
Disconnect-SPOService

From <https://techcommunity.microsoft.com/t5/sharepoint/not-able-to-open-a-sharepoint-modern-site-using-sharepoint/m-p/262603> 
```


### Could Not Load File Or Assembly Or One Of Its Dependencies – Issue In SharePoint Farm Solution

To avoid this error, go Package.package in your solution as show below
In Package.package window, go to Advanced tab and give source path to your dll and click on OK.
 
From <https://www.sharepointpals.com/post/could-not-load-file-or-assembly-or-one-of-its-dependencies-issue-in-sharepoint-farm-solution/> 

### Register Client ID
```
https://skydrive3m.sharepoint.com/sites/GCCN/_layouts/15/appregnew.aspx
https://skydrive3m.sharepoint.com/sites/GCCN/_layouts/15/appinv.aspx

<AppPermissionRequests>
    <AppPermissionRequest Scope="http://sharepoint/content/sitecollection/web" Right="FullControl"/>
</AppPermissionRequests>

https://www.ktskumar.com/2017/01/access-sharepoint-online-using-postman
https://docs.microsoft.com/en-us/sharepoint/dev/sp-add-ins/add-in-permissions-in-sharepoint
```