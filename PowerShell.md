### Not able to open a SharePoint modern site using SharePoint Designer

```
$cred = Get-Credential
Connect-SPOService -Url https://TENANTNAME-admin.sharepoint.com -credential $cred
Set-SPOSite -Identity https://TENANTNAME.sharepoint.com/sites/SITENAME -DenyAddAndCustomizePages $false
 
# to test if it changed
$site = Get-SPOSite -Identity https://firemountain.sharepoint.com/sites/Office365Training
$site.DenyAddAndCustomizePages
Disconnect-SPOService

```

### Update user profile for user whose account name has changed in AD
```	
Get-SPUser "i:0#.w|domain\account" -web "http://sp2013/sites/it"	
Set-SPUser "i:0#.w|domain\account"  -SyncFromAD -web "http://sp2013/sites/it"
```