# Update Author
```
 var ctx = new SP.ClientContext.get_current();
      var list = ctx.get_web().get_lists().getByTitle("Test");
      var item = list.getItemById(26);
      item.set_item("Author", 764);
      item.update();
      ctx.executeQueryAsync(
         function () {console.log("Done") },
      function () {console.log("Error")}
);
```
# Start Workflow
```
<script type="text/javascript" src="/_layouts/15/sp.js"></script>
<script type="text/javascript" src="/_layouts/15/sp.core.js"></script>
<script type="text/javascript" src="/_layouts/15/sp.runtime.js"></script>
<script type="text/javascript" src="/_layouts/15/sp.workflowservices.js"></script>


function startWorkflow(itemID, subID) {

    var context = SP.ClientContext.get_current();
    var web = context.get_web();

    var wfServiceManager = SP.WorkflowServices.WorkflowServicesManager.newObject(context, web);

    var subscription = wfServiceManager.getWorkflowSubscriptionService().getSubscription(subID);

    context.load(subscription);

    context.executeQueryAsync(
        function(sender, args){
            console.log("Subscription load success. Attempting to start workflow.");        
            var inputParameters = {};

            wfServiceManager.getWorkflowInstanceService().startWorkflowOnListItem(subscription, itemID, inputParameters);

            context.executeQueryAsync(
                function(sender, args){ console.log("Successfully starting workflow."); },
                function(sender, args){ 
                    console.log("Failed to start workflow.");
                    console.log("Error: " + args.get_message() + "\n" + args.get_stackTrace());
                }
            );
        },
        function(sender,args){
            console.log("Failed to load subscription.");
            console.log("Error: " + args.get_message() + "\n" + args.get_stackTrace());
        }
    );
}

EecuteOrDelayUntilScriptLoaded(function () {
  startWorkflow(20,'{BFBD8116-D9D8-4B5B-8C06-BE759043B739}')
}, "sp.workflowservices.js");
```

# Inherit Permission
```
function inheritPermission(id){
    var ctx = new SP.ClientContext.get_current();
    var list = ctx.get_web().get_lists().getByTitle("Team Documents");
    var item = list.getItemById(id);
    //item.breakRoleInheritance(false, true);
    item.resetRoleInheritance();
    //item.update();
    ctx.executeQueryAsync(
      function () {console.log("Done") },
      function () {console.log("Error")}
    );
}

```
# Set permission for specific user
```
var context = SP.ClientContext.get_current();
 var oUser = context.get_web().get_siteUsers().getById("1073741822");
 var oWeb=context.get_web();
 var collRoleDefinitionBinding = SP.RoleDefinitionBindingCollection.newObject(context);
 collRoleDefinitionBinding.add(context.get_web().get_roleDefinitions().getByType(SP.RoleType.administrator));
 oWeb.get_roleAssignments().add(oUser, collRoleDefinitionBinding);

context.load(oWeb);
context.load(oUser);

 context.executeQueryAsync(onQuerySucceeded, onQueryFailed);

 function onQuerySucceeded(sender, args) {
  
 console.log('given access to specific users');
 }
  
 function onQueryFailed(sender, args) {
  
 console.log(args);
 }
```

# Set permission for specific group
```
var context = SP.ClientContext.get_current();
 var oUser = context.get_web().get_siteUsers().getByLoginName("c:0-.f|rolemanager|spo-grid-all-users/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx");;
 var oWeb=context.get_web();
 var collRoleDefinitionBinding = SP.RoleDefinitionBindingCollection.newObject(context);
 collRoleDefinitionBinding.add(context.get_web().get_roleDefinitions().getByType(SP.RoleType.contributor));
 oWeb.get_roleAssignments().add(oUser, collRoleDefinitionBinding);

context.load(oWeb);
context.load(oUser);

 context.executeQueryAsync(onQuerySucceeded, onQueryFailed);

 function onQuerySucceeded(sender, args) {
  
 console.log('given access to specific users');
 }
  
 function onQueryFailed(sender, args) {
  
 console.log(args);
 }
```
