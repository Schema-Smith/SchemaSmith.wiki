### What is a product?

A `product` is the entry point for describing if the server you are targeting is valid to apply against.  It also allows you to define the order in which each [[Template]] should be updated.

An example from the [Test Product](https://github.com/Schema-Smith/SchemaSmithyFree/blob/main/TestProducts/ValidProduct/Product.json)
```json
{
    "Name": "TestProduct",
    "ValidationScript": "SELECT CAST(CASE WHEN EXISTS(SELECT * FROM master.dbo.sysdatabases WHERE [name] = '{{MainDB}}') THEN 1 ELSE 0 END AS BIT)",
    "TemplateOrder": [
        "Main",
        "Secondary",
        "Bogus"
    ],
    "ScriptTokens": {
        "SecondaryDB": "TestSecondary",
        "MainDB": "TestMain",
        "ReleaseVersion": "1.0.0"
    }
}
```

#### Properties:
* `Name` This is used for tracking whether a [migration script](Migration-script.md) has been run or not and also which product owns a given table.
* `ValidationScript` This prevents a user from accidentally applying a product against the wrong server.  It can be any sql that defines what makes up your product as long as the result is a scalar true or false value (BIT).
* `TemplateOrder` A [template](Template.md) is a metadata representation of a database.  With this property you define the order of processing. Any template not named in this list will be ignored by the tool.
* `ScriptTokens` You can define as many script tokens as you require.  A script token allows you to variablize concepts and defer defining them until runtime.  Script tokens are processed within any script defined in the `product.json` file.  In the example above, you can see the MainDB script token is being used in the ValidationScript to find the database named `TestMain`.  

The real power of products come into play when you have multiple code bases targeting the same databases.  You can define multiple products and divide the ownership of objects just as you do with any other application code.