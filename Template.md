## What is a template?

A template is a metadata representation of a database.  Conceptually, in object-oriented terms, a template is a class and a database is an instance.  A template defines what a database should `look like`.

The `Test Product` has multiple templates defined:

[the main template](https://github.com/Schema-Smith/SchemaSmithyFree/blob/main/TestProducts/ValidProduct/Templates/Main/Template.json)

```json
{
  "Name": "Main",
  "DatabaseIdentificationScript": "SELECT [name] FROM master.dbo.sysdatabases WHERE [name] = '{{MainDB}}'",
  "VersionStampScript": "PRINT '{{ReleaseVersion}}'"
}
```

[the secondary template](https://github.com/Schema-Smith/SchemaSmithyFree/blob/main/TestProducts/ValidProduct/Templates/Secondary/Template.json)

```json
{
  "Name": "Secondary",
  "DatabaseIdentificationScript": "SELECT [name] FROM master.dbo.sysdatabases WHERE [name] = '{{SecondaryDB}}'",
  "VersionStampScript": "PRINT '{{ReleaseVersion}}'"
}
```

## Properties defined
| Property | Description |
| :--- | ---- |
| Name | The name of the template is referenced by the `TemplateOrder` in the [[product.json|Product]].|
| DatabaseIdentificationScript | A result set containing the names of every database that is of `this type`.|
| VersionStampScript | This script is run last when updating a database of `this type`.  Whatever is in this script block will be executed as a non query (ie, like an insert/update script). |
| UpdateFillFactor | Whether index fill factors should be updated within this template. Default true. |
| BaselineValidationScript | Optional script to ensure that your template has a proper baseline version.  It can be any sql needed to validate that your template is currently at a valid baseline version as long as the result is a scalar true or false value (BIT). This can help prevent accidentally applying an old version and creating an outage. |

> [!IMPORTANT]
> If there is a high amount of drift within your databases with index fill factors, you may elect to fix this over time instead of paying for all the index recreations at one time.  An alternative is the judicial use of incremental releases targeting a few objects per release cycle.   

With the proper definition of templates, you can enable some powerful patterns like the `Multi-Tenant Database Registry`. 
