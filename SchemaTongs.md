### What is SchemaTongs

`SchemaTongs` is a command-line tool for extracting all of your database objects into files that can be consumed by [[SchemaQuench]].  A normal workflow is to first use `SchemaTongs` to extract all of your objects.  After the initial setup of your repository, you can either directly edit your repository files and lean on your CI or use `SchemaTongs` to extract your objects from your local server after you have your changes worked out and check-in those files.  

Simply point the application at each of your databases and everything within them will be extracted out to the folder of your choosing.  

### Quick start

#### appSettings.json
| Setting | Value |
| :--- | :--- |
| Target:Server    | The server to connect and extract from. |
| Target:User.     | The user to authenticate with.  Leave blank to use windows authentication. |
| Target:Password  | The password to authenticate with.  Leave blank to use windows authentication. |
| Target:Database  | The database to extract from. | 
| Target:Directory | The path to write the metadata files to. |

After setting up the `appSettings.json` file run the application from the command line and tongs will begin the extraction process.  The same concepts for how to override [[appSettings.json]] for [[SchemaQuench]] apply to `SchemaTongs`.

### What is exported

| Objects | Directory |
| :--- | :--- |
| Tables | `Target:Directory`\Tables |
| Schemas | `Target:Directory`\Schemas |
| User Defined Types | `Target:Directory`\DataTypes |
| User Defined Functions | `Target:Directory`\Functions |
| Views | `Target:Directory`\Views |
| Stored Procedures | `Target:Directory`\Procedures |
| Triggers | `Target:Directory`\Triggers |
| Full Text Catalogs | `Target:Directory`\FullTextCatalogs |
| Full Text Stop Lists | `Target:Directory`\FullTextStopLists |
