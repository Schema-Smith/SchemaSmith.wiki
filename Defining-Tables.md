Tables are defined via JSON files in an intuitive metadata format.
 
### Sample from the `Test Product` [TestTable](https://github.com/Schema-Smith/SchemaSmithyFree/blob/main/TestProducts/ValidProduct/Templates/Main/Tables/dbo.TestTable.json)
```json
{
	"Schema": "[dbo]",
	"Name": "[TestTable]",
	"CompressionType": "NONE",
	"Columns": [
		{
			"Name": "[TestID]",
			"DataType": "UNIQUEIDENTIFIER"
		},
		{
			"Name": "[ParentID]",
			"DataType": "UNIQUEIDENTIFIER",
			"Nullable": true
		},
		{
			"Name": "[DateCreated]",
			"DataType": "DATETIME",
			"Nullable": true
		},
		{
			"Name": "[Status]",
			"DataType": "TINYINT",
			"Default": "0",
			"CheckExpression": "",
			"ComputedExpression": "",
			"Persisted": false
		},
		{
			"Name": "[SomeText]",
			"DataType": "VARCHAR(2000)",
			"Nullable": true
		}
	],
	"Indexes": [
		{
			"Name": "[CIX_TestTable_DateCreated]",
			"Clustered": true,
			"IndexColumns": "[DateCreated]",
			"CompressionType": "NONE",
			"UniqueConstraint": false,
			"ColumnStore": false,
			"FillFactor": 100,
			"IncludeColumns": "",
			"FilterExpression": ""
		},
		{
			"Name": "[PK_TestTable]",
			"PrimaryKey": true,
			"Unique": true,
			"IndexColumns": "[TestID]"
		}
	],
	"ForeignKeys": [
		{
			"Name": "[FK_SelfReference]",
			"Columns": "[ParentID]",
			"RelatedTableSchema": "[dbo]",
			"RelatedTable": "[TestTable]",
			"RelatedColumns": "[TestID]",
			"CascadeOnDelete": false,
			"CascadeOnUpdate": false
		}
	],
	"CheckConstraints": [
		{
			"Name": "[CK_Test]",
			"Expression": "[Status] < 20"
		}
	],
	"Statistics": [
		{
			"Name": "[ST_Test]",
			"Columns": "[Status]",
			"SampleSize": 100,
			"FilterExpression": ""
		}
	],
	"FullTextIndexes": [
		{
			"FullTextCatalog": "MyCatalog",
			"KeyIndex": "PK_TestTable",
			"ChangeTracking": "OFF",
			"StopList": "MyStopList",
			"Columns": "[SomeText]"
		}
	]
}
```

### Supported concepts:
* Schema
* Table compression
* All column data types
* Check and column expressions
* Persisted columns
* Indexes and statistics
* Foreign keys
* Table level check constraints
* Full text indexes

If you do not require a property, for example, table compression, simply do not include it in the definition.  In most cases, as long it is not something that is required (like name), you can reasonably expect it to default as you would think.  If there is any doubt, you can always look at the [update logic](https://github.com/Schema-Smith/SchemaSmithyFree/blob/main/SchemaQuench/Scripts/SchemaSmith.TableQuench.sql).  