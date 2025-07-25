# [[SchemaTongs]] - The first step is to extract your existing structure into files ready for source control using SchemaTongs
* Choose your "gold copy" and extract it to create an initial product.
* It is a good idea to extract existing databases one by one and use a tool such as BeyondCompare to get a clear picture of drift and to understand what changes will occur when this new [[template]] is used to "true up" each one. You may find changes that you want to add to or remove from your `template` during this comparison process.
* Assess the impact of the required changes. You may need to modify code for views or stored procedures in some way to account for environmental differences. Synonyms can be helpful if you have inconsistent naming conventions across servers.
* Consider the time to add or modify indexes and other potentially long running impacts. Consider data cleanup for missing unique indexes or foreign key constraints to ensure the data is in a safe state to apply them. You may need to roll out this new process in "layers" or digestible pieces if the time will exceed allowable maintenance windows.
* Add any needed [[migration scripts]] to validate the data cleanup and perform a final cleaning at the time of update to deal with any bad data that might have been introduced between a manual cleanup and the eventual application of the missing constraints or indexes
* The end goal is to repair and eliminate drift but you can't craft a sword with a single hammer blow. If you attempt to rush a complicated forge you might snap the metal and ruin the whole piece. We allow starting small and adding new objects over time. You don't have to fix the entire DB at once.
* The intent is that each type of database becomes a template and all databases of that template will be brought into alignment.

# Source Control - Now that you have your [[product]] defined, you'll want to get it under source control
* From this point your schema changes will be very easy to see and track via source control just like your other source code. See [[Examining The Product Repository Structure]] for information on how the files will be laid out on disk.
* Socialize this new process and have people begin making changes here rather than your previous location. 
* It is very strongly recommended to start out with gatekeepers (ie. codeowners in git) who must approve the PRs to ensure that the new repository is being used correctly. Especially in the beginning you might need both old and new as you migrate to this new approach and slowly clean up the drift. You need the same group approving both old and new repositories to ensure changes are checked into the correct location.
* You can create a separate repository or you can simply add these files in a folder under your product source code repository to make the code and metadata commits atomic and connected. The organization of this content and how it applies to your releases is totally up to your process.

# [[SchemaQuench]] - Now that you have your structure under source control it's time to begin applying the changes with SchemaQuench
* Use the product validation script to ensure you will only apply to the correct server(s)
* Use the database identification script for each template to find all databases of the given type
* Both the product and template definitions include the ability to both stamp and validate a version. You can use these scripts to validate that you're not unintentionally applying an older version.
* Deployment can be automated in a number of ways. We've had good success with Octopus to orchestrate the deployment but a number of tools exist. Simply deliver the command line application and the contents of your product folders, [set up the config](./appSettings.json) to point to the product location (`SchemaPackagePath`) and execute the application to apply the update. Since it is simply running scripts there is no hard requirement to run directly from the server being updated, that is entirely up to your own preferences and requirements for access.
* This deployment should become part of your CI/CD processes
* Continue to add missing pieces over time until your "true up" is completed and then eliminate any legacy deployment process to keep everything until a single source of truth in your source control for simple and efficient change tracking.

# Additional Considerations
* Add migration scripts for seed data. This can be either a one time add or an ongoing delivery that ensures all expected data for a given table is present and up to date. Having those scripts can allow you to set up new environments or databases more easily when needed.
* We try to handle structure changes for you in an automated fashion but not all changes can be automated such as cleaning up bad data. Make use of the migration scripts before and after the database update to handle any cleanup or edge cases that might come up.
* Migration scripts can be used to handle table and column renames because we don't have a way at present to automate those for you.
* We do not currently drop procedures, views, triggers, etc. when you remove the scripts from the repository. We don't control the content of the script files or the naming convention so the removal of deprecated objects should be done via a migration script.
* If you have a specific need that doesn't seem to be addressed in these tools, please reach out to support (Support@SchemaSmith.com). We will attempt to provide guidance or put the item up for consideration on our roadmap.