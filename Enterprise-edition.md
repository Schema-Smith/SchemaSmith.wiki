### Additional features for Enterprise licensees

|Tool|Feature|
| - | - |
|SchemaQuench||
||[Additional appSettings.json settings](#additional-appSettingsjson-settings)|
||[Json validation of schema files](#json-validation-of-schema-files)|
||[Custom property support](#custom-property-support)|
||[Threaded database updates](#threaded-database-updates)|
||[Script tokens](#script-tokens) supported in all scripts|
||[Query tokens](#query-tokens-enterprise-only)|
||[File tokens](#file-tokens-enterprise-only)|
||[Query File tokens](#query-file-tokens-enterprise-only)|
||[Customizable Product and Template script folders](#customizable-product-and-template-script-folders)|
||[Secondary Server Support](#secondary-server-support)|
||Support for [index only table quenches](#index-only-table-quenches)|
||[Hooks for custom table drop and restore processes](#hooks-for-custom-table-drop-and-restore-processes)|
|SchemaHammer||
||UI for maintaining, refactoring and applying metadata in development|

### Additional appSettings.json settings

In addition to what is documented in [[appSettings.json]] there are a few additional options in the Enterprise edition.

| Setting | Value |
| :--- | :--- |
| Target:SecondaryServers | The secondary server(s) to quench.  The login information must be identical to the primary.  Secondary servers are for supporting the other, non-primary servers in a clustered setup. Can be a list if there are multiple servers setup in the cluster. |
| MaxThreads | Defaults to 10 (max of 20 allowed).  The number of [threaded updates](#threaded-database-updates) that happen simultaneously for each template being quenched. |

### Json validation of schema files

In the root of your product, if there is a folder named `.json-schemas` with a file in it named `tables.schema` it will be loaded and validated against.  `SchemaHammer` uses this file to drive SchemaHammer editor behavior for [custom properties](#custom-property-support).  It can also be useful for setting up a github action to validate your schemas on check-in.  

### Custom property support

You can project your own metadata on top of the standard table definition by adding custom properties and types to the table schema.  This allows you to do things like add your own documentation property to each table.  When you view a table in `SchemaHammer` you would see this documentation property like it just another property of the table.  Upon quenching the table, that property will become available as a [TableSchema script token](#script-tokens) for you to handle in a custom manner at runtime (ie, you could add this documentation as an extended property to the table in question).  

### Threaded database updates

If a template defines multiple databases, each of those updates occur in a thread.  This is defined in the configuration file in the option `MaxThreads`, the default is 10.

### Script tokens

The free version supports script token declaration within the product definition and use within the sql scripting keys of the product.json and template.json files.  

The enterprise edition allows you to:
* Define script tokens in templates.
* Reference any script token within any sql script (including migration scripts and object scripts).
* The `TableSchema` token is automatically added at the template level and contains a json array of all of the table json objects.    

> [!IMPORTANT]
> If a token is defined in both the product and template, location closest to the script wins.  In other words, if there is script token being used with a stored procedure, the template token would be used.  If the token were being used with in the product validation script, the product one would be used.

### Query tokens (Enterprise ONLY)

Query tokens can be defined like regular script tokens within either the product or template definition.  They have a special prefix `<*Query*>` in the value of the token to denote this type.  The sql query is executed for each database in the template, or once for a product and the first column from the resultset is collected with each row becoming a line in the string that is replaced.  

For the following example:

```json
{
    "ScriptTokens": {
        "DatabaseList": "<*Query*>SELECT [Name] FROM master.dbo.sysdatabases WHERE [Name] IN ('master', 'tempdb') ORDER BY [Name]"
    }
}
```

the value that would be in the key `DatabaseList` would be

```plaintext
master
tempdb
```

### File tokens (Enterprise ONLY)

File tokens are similar to query tokens except that instead of query, a file is loaded into the value.  There are two types of file tokens, file and binary.  File has the prefix `<*File*>` and binary has `<*BinaryFile*>` in the value of the token to denote its type.  

For the following example:

```json
{
    "ScriptTokens": {
        "MyTableData": "<*File*>Tables/dbo.MyTable.data",
        "CLRFunction": "<*BinaryFile*>Files/CLR.dll"
    }
}
```

You could have json file content loaded in to the MyTableData token so that in a later script you could insert it into a table.  Likewise for binary content, you can have a file loaded so you could register an assembly or insert an image into a table.

### Query File tokens (Enterprise ONLY)

This is a hybrid of the file and query tokens. The content of the file is loaded and then executed as a query and the results are stored in the token just like a Query token would be. This allows taking more complex queries and putting them into a .sql file for easier editing with syntax highlighting. A Query File has the prefix `<*QueryFile*>`

For the following example:

```json
{
    "ScriptTokens": {
        "MyGeneratedCode": "<*QueryFile*>Query Files/Generate select list for latest column definition.sql"
    }
}
```

The script located in the indicated file is loaded and executed like a query token to produce the output that will be added in place of the token. 

> [!TIP]
> The scripts in both `Query` and `QueryFile` tokens can use non-query script tokens which will be resolved prior to executing the script to generate the token value.

### Customizable Product and Template script folders

Because products and templates have different scopes in the quench process (product is global in scope and template is database by database), they each have their own folder customizations that can be done.  

| Folder type | Property | Description |
| :--- | :--- | :--- |
| Product | | |
|         | FolderPath | The relative path from the product json file where this particular folder can be found. | 
|         | ServerToQuench | One of `Primary` `Secondary` or `Both`.  Default is `Primary`.  This property allows support for clustered installations.  Some actions, like creating logins, need to occur on both the primary and secondary servers.  Other actions, like function creation, only need to occur on the primary since it will be synchronized.  The configuration for the primary and [secondary servers](#secondary-server-support) is setup in the [[appSettings.json]] file. |
|         | QuenchSlot | One of `Before` or `After`.  This allows for before and after product scripting. |
| Template | | |
|          | FolderPath | The relative path from the template json file where this particular folder can be found. |
|          | QuenchSlot | One of `Before`, `Objects`, `AfterTablesObjects` or `After`.  `Before` and `After` are similar to the product level letting you configure things at the start and end of the database quench.  `Objects` are the slot for common sql objects like `functions`, `views` or `stored procedures`.  `AfterTablesObjects` are done just after quenching tables and just before the `After` slot. A common use case for this slot would be for applying `Triggers`. Both of the object slots retry applying objects until all dependency order issues are resolved or the same error(s) remain and no more progress can be made. |

A sample product script folder setting may be something like this added to your `product.json`:
```json
{
    "ScriptFolders": [
        { "FolderPath" : "Before Product", "QuenchSlot" : "Before" },
        { "FolderPath" : "Jobs", "QuenchSlot" : "After", "ServerToQuench" : "Both" },
        { "FolderPath" : "After Product", "QuenchSlot" : "After" }
    ],
}
```
> [!TIP]
> The `Before Product` and `After Product` are defaulting the `ServerToQuench` to `Primary` taking unnecessary clutter out of the json and calling out `Jobs` as having something more atypical in its setup.

A sample template script folder setup may be something like this added to your `template.json`:
```json
    "ScriptFolders": [
        { "FolderPath" : "MigrationScripts/Before", "QuenchSlot" : "Before" },
        { "FolderPath" : "Schemas", "QuenchSlot" : "Objects" },
        { "FolderPath" : "DataTypes", "QuenchSlot" : "Objects" },
        { "FolderPath" : "FullTextCatalogs", "QuenchSlot" : "Objects" },
        { "FolderPath" : "FullTextStopLists", "QuenchSlot" : "Objects" },
        { "FolderPath" : "Functions", "QuenchSlot" : "Objects" },
        { "FolderPath" : "Views", "QuenchSlot" : "Objects" },
        { "FolderPath" : "Procedures", "QuenchSlot" : "Objects" },
        { "FolderPath" : "Triggers", "QuenchSlot" : "AfterTablesObjects" },
        { "FolderPath" : "MigrationScripts/After", "QuenchSlot" : "After" }
    ]
```
> [!IMPORTANT]
> The order the folders are declared is the order they will be processed within their respective slots.  In other words, if in the example above you moved `Schemas` above `MigrationScripts/Before`, the order processed would still be `MigrationScripts/Before`, `Schemas`, `DataTypes` and so on.

### Secondary Server Support

Schema Quench supports clustered sql server installations.  There are at least two cases where you may need to quench parts of your configuration against a secondary set of servers:

* Logins 
* Jobs

Secondary servers can be defined in the [[appSettings.json|Additional appSettings.json settings]] and configured for use in [Product Script Folders](#customizable-product-and-template-script-folders).  

Additionally there is the ability to add the `ServerToQuench` in the template.json which can be `Primary`, `Secondary` or `Both` just like the product folder definition.  A use case for this would be to apply objects to master on both servers or any database not part of the availability group.

### Index Only Table Quenches

This option is for use cases such as:
* Supporting products that use transactional replication and need to have different indexes in the replica than in the publisher.  
* Maintaining indexes on a self hosted 3rd party database.

For these use cases, you can define your tables with just the `schema`, `name` and `indexes` properties.

This option can be defined in the `template.json` like:
```json
{
    "IndexOnlyTableQuenches": true  
}
```
The default is false.

A table using this would be defined like:
```json
{
    "Schema": "[dbo]",
    "Name": "[MyTable]",
    "Indexes": [
        {
            "Name": "[MyClusteredIndex]",
            "Clustered": true,
            "IndexColumns": "[ID]"
        }
    ]
}
```
When this table is quenched, only the indexes will be maintained and the table structure is being maintained through the article setup or some other means.

### Hooks for custom table drop and restore processes

When SchemaQuench detects that a table should be dropped, ie it was once defined in the product but has been removed, it looks to see if there is a stored procedure named `[SchemaSmith].[CustomTableDrop]`.  If there is such a procedure, it calls it passing the `schema` and `name` of the table as the first and second parameters respectively and skips actually dropping the table.  

Similarly, near the beginning of the quench process, an attempt is made to restore tables that had been custom dropped previously.  This hook expects a stored procedure named `[SchemaSmith].[CustomTableRestore]` passing the same `schema` and `name` parameters.  

These hooks allow you to time delay dropping tables or to perform some custom backup procedure or whatever else your process may require.  