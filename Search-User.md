**PnP**
`$pnp.sp.profiles.getPropertiesFor(loginName).then(function(result) {
    var props = result.UserProfileProperties.results;
    var manager=af.getProperty(props,"Key","Manager");
    manager=manager[0].Value;
    console.log(manager);
    $pnp.sp.web.ensureUser(manager).then(function (user)
    {
        var u = user;
        var userId= user.data.Id;
    });
}).catch(function(err) {
    af.error("Submission failed: " + err);
});`


**CSOM**
`KeywordQuery keywordQuery = new KeywordQuery(_ctx);
keywordQuery.QueryText = text;                     
keywordQuery.TrimDuplicates = true;                        
keywordQuery.SourceId = Guid.Parse("B09A7990-05EA-4AF9-81EF-EDFAB16C4E31");
SearchExecutor searchExecutor = new SearchExecutor(_ctx);
ClientResult results = searchExecutor.ExecuteQuery(keywordQuery);
_ctx.ExecuteQuery();
if (results.Value[0].RowCount > 0)
{
    foreach (var resultRow in results.Value[0].ResultRows)
    {
        lstMetadata.Add(resultRow["PreferredName"].ToString());
    }
}`