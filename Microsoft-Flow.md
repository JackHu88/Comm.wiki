### Call SharePoint Office 365 REST API
https://www.sharepointpals.com/post/step-by-step-procedure-to-call-sharepoint-office-365-rest-api-from-microsoft-flow/


### Calling Microsoft Flow from your application
https://flow.microsoft.com/fr-fr/blog/call-flow-restapi/

### Using Rest API in PowerApps
https://powerapps.microsoft.com/en-us/blog/using-azure-functions-in-powerapps/

The remote server returned an error: (503) Server Unavailable.

https://sharepoint.stackexchange.com/questions/146499/sharepoint-2013-online-adding-a-user-to-a-group-using-a-workflow

https://xxx.sharepoint.com/_api/web/sitegroups/getbyname('Anti-Fake Dev Approver')/users



https://xxx.sharepoint.com/_api/web/lists/GetByTitle('Market Sweeps')/items?$filter=Step_x0020_Due_x0020_Date eq '2017-04-20'



$filter= (Start_Date ge datetime'2016-04-02T07:00:00.000Z') and (End__Date le datetime'2016-04-03T03:30:00.000Z')

http://www.ashokraja.me/articles/How-to-view-output-from-SharePoint-2013-REST-API-as-JSON-instead-of-Atom-XML



https://flow.microsoft.com/zh-cn
https://flow.microsoft.com/zh-cn/guided-learning/learning-introducing-flow/
https://flow.microsoft.com/zh-cn/documentation/getting-started/


http://www.infoq.com/cn/news/2016/06/Microsoft-Cloud-Workflow


https://flow.microsoft.com/zh-cn/documentation/prevent-data-loss/


Basic
Windows

```
If(
    IsEmpty('BSO List'), 
If(SearchInput.Text ="", 
Filter('Channel Partner', gtDocStatus=Dropdown1.Selected.Value And AppAuthorID=UserPin),
SortByColumns(
Filter('Channel Partner', StartsWith(gtDocSerialNo,SearchInput.Text) Or StartsWith(ContractNo,SearchInput.Text)),
     "gtSubmitDate",Ascending)),
If(SearchInput.Text ="", 
Filter('Channel Partner', gtDocStatus=Dropdown1.Selected.Value),
SortByColumns(
Filter('Channel Partner', StartsWith(gtDocSerialNo,SearchInput.Text) Or StartsWith(ContractNo,SearchInput.Text)), 
"gtSubmitDate",Ascending)))
```

### MS Flow update "multiple people or group" field 

https://powerusers.microsoft.com/t5/Building-Flows/Flow-cannot-update-quot-multiple-people-or-group-quot-field/td-p/132466

1. Initiate a variable of type "Array". Ex. 'arrEmails'
2. Use Action 'Resolve Person'
 I noticed a value, "SharePoint expanded user field".  Appending this value directly into an array simplified the whole Flow; 
3. Now go to your action where you want Add/update Multiple User Field.
4. Click on the the icon near the Text box(Your User Field) 'Switch to input entire array'.
Once done you will see a multiline textbox for adding array.
5. Add Array Variable to that input box.

![](https://powerusers.microsoft.com/t5/image/serverpage/image-id/86743i0475DB67536FDD10/image-size/large?v=1.0&px=999)

### Microsoft Flow Trigger Conditions
```
@equals(triggerBody()?['Business_x0020_Unit']?['Value'], 'Indiana')
```
![](https://powerusers.microsoft.com/t5/image/serverpage/image-id/85805iCB07C5AF82A43121/image-size/large?v=1.0&px=999)



