## [[SchemaTongs]] 
### The first step is to extract your existing structure into files ready for source control
* See the [[SchemaTongs Walkthrough]] to help you get started with the tool.
* Choose the database that should be the "gold copy" and extract it to create an initial product.
* Extract existing databases one by one and use a text comparison tool, such as BeyondCompare, to get a clear picture of the drift between databases.  Understanding what kind of changes will occur when this new [[template]] is used to "true up" each one is critical. You may find changes that you want to add to or remove from your `template` during this comparison process.
* Assess the impact of the changes. You may need to modify code for views or stored procedures in some way to account for environmental differences. Synonyms can be helpful if you have inconsistent naming conventions across servers.
* Consider the time to add or modify indexes and other potentially long running impacts. Consider data cleanup for missing unique indexes or foreign key constraints to ensure the data is in a safe state to apply them. You may need to roll out this new process in "layers" or digestible pieces if the time to apply the changes will exceed allowable maintenance windows.
* Add any needed [[migration scripts]] to validate the data cleanup and perform a final cleaning at the time of update to deal with any bad data that might have been introduced between a manual cleanup and the eventual application of the missing constraints or indexes.
* The end goal is to repair and eliminate drift but you do not craft a sword with a single hammer blow. If you attempt to rush a complicated forge you might snap the metal and ruin the whole piece. Starting small and adding new objects over time is a good practice.  The entire database does not have to be fixed in one pass.
* The goal should be that each type of database becomes a template and all databases of that template will be brought into alignment.

## Source Control 
### With the [[product]] defined, it is time to get it under source control
* From this point your schema changes will be very easy to see and track via source control like your other source code. See [[Examining The Product Repository Structure]] for information on how the files will be laid out on disk.
* Socialize this new process and have people begin making changes here rather than your previous location. 
* It is strongly recommended to start with gatekeepers (`code owners` in git) who must approve pull requests to ensure the new repository is being used correctly. In the beginning, you may need both the old and new system as you migrate to this new approach and slowly clean up the drift. The same group should be approving all changes going into the old and new repositories to ensure changes are checked into the correct location.
* You can create a separate repository or you can simply add these files in a folder under your product repository to make the code and metadata commits atomic and connected. The organization of this content and how it applies to your releases is totally up to your process requirements.

## [[SchemaQuench]] 
### Now it is time to begin applying changes 
* See the [[SchemaQuench Walkthrough]] to help you get started with the tool.
* Use the [product validation script](./Product) to ensure you will only apply to the correct server(s).
* Use the [database identification script](./Template) for each template to find all databases of the given type.
* Both the product and template definitions include the ability to stamp and validate a version. Use these scripts to validate that you are not unintentionally applying an older version.
* Deployment can easily be automated. 
  - Deliver the command line application and the contents of your product folders
  - [Set up the config](./appSettings.json) to point to the product location (`SchemaPackagePath`) 
  - Execute the application to apply the update. 
* There is no requirement to run directly from the server being updated, that is up to your own preferences and requirements for access.
* This deployment should become part of your CI/CD process.
* Continue to add missing pieces over time until your "true up" is completed. 
* Eliminate any legacy deployment process to keep everything under a single source of truth in source control for simple and efficient change tracking.

## Additional Considerations
* Add migration scripts for seed data. This can be either a one time add or an ongoing delivery that ensures all expected data for a given table is present and up to date. Having these scripts can allow you to set up new environments or databases in an automated fashion when needed.
* Not all changes can be automated, such as cleaning up bad data. Make use of migration scripts before and after the database update to handle any cleanup or edge cases that might come up.
* Migration scripts should be used to handle table and column renames.  
* We do not drop database objects such as procedures, views and triggers. Consider removing them in two releases.  In the first, replace the current object with a drop if exists.  In the next, delete it from source control.  

If you have a specific need that is not addressed, please reach out to support@SchemaSmith.com. We will attempt to provide guidance or put the item up for consideration on our roadmap.