## SharePoint List Copier
This tool was purpose built to copy a list in one location to a list in another. It uses a very simple comma-delimited convention for creating mappings (ex. Title->Title,Person_ID->Person_ID) and allows for formats to be added to the mappings to transform the resulting fields.

**Example:**
I first create an instance of the ListCopier:


    ListCopier copier = new ListCopier("https://somesite.com/sites/it/development/test/brent-test", "TestList", "https://somesite.com/sites/it/development/test/brent-test", "TargetList");

Then I can add my mappings to it:

                //get delimited list of column maps source->target
                colMap = "Title->Title,Person_ID->Person_ID,Person_Name->Person_Name,Person_Name->FirstName,Person_Name->LastName";
              
                //add column list to copier 
                copier.AddColumnMaps(colMap);

Then formats:

                //add formats
                Func<string, string> f1 = x => x.Split(' ')[0];
                copier.AddColumnFormat("FirstName", f1);
                Func<string, string> f2 = x => x.Split(' ')[1];
                copier.AddColumnFormat("LastName", f2);

And finally, copy:

                //copy            
                copier.CopyListItems();