## Using SchemaQuench

This guide continues the [walkthrough](./SchemaTongs-Walkthrough) started with `SchemaTongs` and assumes you already have the [extracted repository](https://schemasmith.com/images/wiki/schematongs/TestProduct.zip).

## Prerequisites

To begin, ensure access to a running Microsoft SQL Server with the test product databases already created.  If you do not have it, you can use this [creation script](https://schemasmith.com/images/wiki/schematongs/create-test-product.sql).  


## Initial Setup

[Install SchemaQuench](https://github.com/Schema-Smith/SchemaSmithyFree/releases/latest) and configure the `AppSettings.json` file with the server, login details and the `SchemaPackagePath` pointed to the directory that contains your `Product.json` file.  The file should look something like:

```json
{
    "Target": {
        "Server": "localhost,1440",
        "User": "TestUser",
        "Password": "****************"
    },
    "WhatIfONLY": false,
    "SchemaPackagePath": "C:/Temp/Tutorial/TestProduct"
}
``` 

## Run SchemaQuench and see that nothing has changed

