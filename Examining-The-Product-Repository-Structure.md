### Opinionated file structure

SchemaQuenchFree has a convention over configuration approach not unlike a Ruby on Rails or Chef project.

Based on the [Test Product](https://github.com/Schema-Smith/SchemaQuenchFree/blob/main/TestProducts/ValidProduct)

```
├── Product.json
└── Templates
    ├── Main
    │   ├── MigrationScripts
    │   │   ├── After
    │   │   └── Before
    │   │       └── MigrationScript1 [ALWAYS].sql
    │   ├── Schemas
    │   │   └── MySchema.sql
    │   ├── DataTypes
    │   │   └── Type1.sql
    │   ├── FullTextCatalogs
    │   │   └── MyCatalog.sql
    │   ├── FullTextStopLists
    │   │   └── MyStopList.sql
    │   ├── Functions
    │   │   └── dbo.MyFunction.sql
    │   └── Views
    │   │   └── dbo.MyView.sql
    │   ├── Procedures
    │   │   └── dbo.MyProcedure.sql
    │   ├── Triggers
    │   │   └── dbo.MyTrigger.sql
    │   ├── Tables
    │   │   └── dbo.TestTable.json
    │   └── Template.json
    └── Secondary
        ├── MigrationScripts
        │   ├── After
        │   │   └── MigrationScript1.sql
        │   └── Before
        ├── Schemas
        ├── DataTypes
        ├── FullTextCatalogs
        ├── FullTextStopLists
        ├── Functions
        ├── Views
        ├── Procedures
        ├── Triggers
        ├── Tables
        └── Template.json
```

### Execution order

The above folder names are the currently supported functions and show the basic execution order with the exception of the `after migration scripts`.  Those will run last within each [[Template]] update loop.  Additionally, after tables are updated, any object that failed to apply before updating tables are applied again until all dependencies are satisfied and no more errors are generated or further progress can not be made because there is a legitimate error. The [[Migration Scripts]] will run only once unless the file name ends with `[ALWAYS]` before the `.sql` extension indicating that it should run with every deployment. The table files should have `.json` for the extension and all other files should have the `.sql` extension and be executable sql code. Other file extensions will be ignored by the SchemaQuench tool.

The Enterprise edition allows for [[customization|Enterprise-edition#customizable-product-and-template-script-folders]] of these folders as well as the addition of new ones if you so choose.