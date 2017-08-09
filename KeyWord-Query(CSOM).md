```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

using System.Data;
using System.Data.SqlClient;
using Microsoft.SharePoint.Client;
using System.Security;
using System.Configuration;
using Microsoft.SharePoint.Client.Search.Query;
using Microsoft.SharePoint.Client.UserProfiles;

namespace SearchUser
{
    class Program
    {

        static void Main(string[] args)
        {
            string account = ConfigurationManager.AppSettings["account"];
            string password = ConfigurationManager.AppSettings["password"];
            string siteUrl = ConfigurationManager.AppSettings["siteUrl"];

            using (ClientContext context = new ClientContext(siteUrl))
            {
                SecureString securepassWord = new SecureString();
                foreach (char c in password.ToCharArray())
                {
                    securepassWord.AppendChar(c);
                }
                context.Credentials = new SharePointOnlineCredentials(account, securepassWord);
                getAllUsers("Jack Hu", context);
            }
        }


        
        static void getAllUsers(String searchTerm, ClientContext clientContext) {
            //Building Keyword query for the search
            var keywordQuery = new KeywordQuery(clientContext);
            keywordQuery.QueryText=searchTerm;
            keywordQuery.SourceId = Guid.Parse("B09A7990-05EA-4AF9-81EF-EDFAB16C4E31");
            keywordQuery.RowLimit=500;
            keywordQuery.TrimDuplicates=false;

            var searchExecutor = new SearchExecutor(clientContext);
            ClientResult<ResultTableCollection>  results = searchExecutor.ExecuteQuery(keywordQuery);

            clientContext.ExecuteQuery();

            foreach (var resultRow in results.Value[0].ResultRows)
            {
                //Console.WriteLine("{0}: {1} ({2})", resultRow["JobTitle"], resultRow["Path"], resultRow["AccountName"]);
                string accountName = resultRow["AccountName"].ToString();
                fetchProfilePropertiesForUsers(clientContext, accountName);
            }
        }


        static void fetchProfilePropertiesForUsers(ClientContext clientContext, String accountName) {
            PeopleManager peopleManager = new PeopleManager(clientContext);

            /*PersonProperties personProperties = peopleManager.GetPropertiesFor(accountName);
            clientContext.Load(personProperties, p => p.AccountName, p => p.UserProfileProperties);
            clientContext.ExecuteQuery();
            foreach (var property in personProperties.UserProfileProperties)
            {
                Console.WriteLine(string.Format("{0}: {1}",
                    property.Key.ToString(), property.Value.ToString()));
            }*/
            
            string[] profilePropertyNames = new string[] { "Manager" };
            UserProfilePropertiesForUser profilePropertiesForUser = new UserProfilePropertiesForUser(
                clientContext, accountName, profilePropertyNames);
            IEnumerable<string> profilePropertyValues = peopleManager.GetUserProfilePropertiesFor(profilePropertiesForUser);
            clientContext.Load(profilePropertiesForUser);
            clientContext.ExecuteQuery();

            foreach (var value in profilePropertyValues)
            {
                //manager
                Console.Write(value);
            }
            Console.ReadLine();
        }


    }
}
```