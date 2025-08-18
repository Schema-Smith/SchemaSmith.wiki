## Overview

**SchemaQuench** is a state-based, opinionated database migration tool inspired by the principles of infrastructure-as-code tools like HashiCorp's Terraform. It enables you to define the desired end state of your SQL Server databases using metadata and applies these definitions to target servers, ensuring consistency and repeatability across environments. We refer to this process as **quenching**.

## Why Choose SchemaQuench?

Traditional migration scripts track changes over time but can become cumbersome and error-prone, especially in complex environments. SchemaQuench offers a declarative approach, focusing on the desired final state rather than the sequence of changes. This methodology:

- **Ensures Consistency**: Aligns your database schema with the defined metadata, reducing discrepancies between environments.
- **Simplifies Version Control**: Treats database schema as code, facilitating easier tracking, reviewing, and auditing of changes.
- **Enhances Automation**: Integrates seamlessly into CI/CD pipelines, promoting automated deployments.

## Where SchemaQuench Fits
```mermaid
graph LR
    A[SchemaTongs: Extract Metadata] --> B[Edit & Revise Metadata with any text editor]
    B --> C[SchemaQuench: Apply Metadata to Target Server]
    C --> D[DataTongs: Extract Seed Data]

    classDef tool fill:#1e2a38,stroke:#4fc3f7,stroke-width:2px,color:#ffffff;
    class C tool;
```

## Quick Start Guide

Follow these steps to get started with SchemaQuench:

1. **Extract Metadata with SchemaTongs**: Use SchemaTongs to cast your existing database schema into metadata files.
2. **Configure Settings**: Set up your `appSettings.json` file to specify connection details, target environment, and other configuration settings.
3. **Run SchemaQuench**: Execute SchemaQuench from the command line to apply your metadata to the target server.

> [!TIP]
> Start by defining a small subset of your database objects. Gradually expand as you gain confidence, ensuring that each step is manageable and verifiable.

## Best Practices

- **Incremental Adoption**: Begin with non-critical objects to familiarize yourself with the tool's workflow.
- **Version Control Integration**: Keep your metadata files under source control to track changes and collaborate effectively.
- **Environment Segregation**: Use different configurations for development, staging, and production to prevent accidental deployments.
- **Regular Validation**: Periodically validate that the target databases match the desired state defined in your metadata.

## Understanding the QuenchSlots
Quenching a template happens as a series of ordered events. Each "slot" must complete successfully before we move to the next except as noted
* Validate the baseline version if a script is provided in the template definition. 
* Apply any `Before` [[Migration scripts]] which are located in `MigrationScripts\Before` under each template. 
* Apply any `Object' scripts which are location in the following folders under each template. Object scripts are always applied and Quench will loop through them to resolve dependencies if possible.
  - Schemas
  - DataTypes
  - FullTextCatalogs
  - FullTextStopLists
  - XMLSchemaCollections
  - Functions
  - Views
  - Procedures
  - Triggers
  - DDLTriggers
* Validate the existing table structures against the table json files and [apply needed updates](#the-table-quench-process)
* Apply any remaining object scripts that failed to apply before the table changes. We look again to resolve dependencies and finally report errors if any scripts failed to apply
* Apply any table data scripts which are located in the `TableData` Folder under each template. 
* Apply any `After` Migration scripts which are located in `MigrationScripts\After` under each template. 
* Stamp the template version if a script is provided in the template

## The Table Quench Process
Quenching tables is accomplished via a stored procedure `SchemaSmith.TableQuench` that we add to each database during the quenching process. This procedure is provided with the json definition for all tables in the product as a template and performs a step by step automated process to reshape them if needed. We cannot automate 100% of every possible change but we do the bulk of the heavy lifting here and provide the migration scripts for the edge cases and things you need to perform beyond this automation. The following are the steps for quenching tables:
* Parse the json definitions into temp tables
* Turn off Temporal Tracking for tables no longer defined temporal
* Collect table level extended properties related to the quench process. Each table is "owned" by a product which is tracked via the extended property `ProductName`
* Validate Table Ownership. We will error if this product definition conflicts with a table already "owned" by another product.
* Identify tables removed from the product
* Drop tables removed from the product
* Collect index level extended properties. Indexes also have a `ProductName` property so that we can drop the indexes that have been removed from the product even if the product is configured with `DropUnknownIndexes` set to false.
* Identify indexes removed from the product
* Detect Column Changes
* Detect Computed Columns Impacted by Other Column Changes
* Detect Column Drops
* Collect Foreign Keys To Drop based on no longer being defined in the product
* Drop Foreign Keys No Longer Defined In The Product
* Identify Fulltext Indexes To Drop Based On Column Changes
* Drop FullText Indexes Referencing Modified Columns
* Collect Existing FullText Indexes
* Identify Indexes To Drop Based On Column Changes
* Fixup Table Compression
* Fixup Index Compression
* Collect Existing Index Definitions
* Detect Index Changes
* Detect Index Renames
* Handle Renamed Indexes And Unique Constraints
* Collect Existing XML Index Definitions
* Detect Xml Index Changes
* Detect Xml Index Renames
* Handle Renamed Xml Indexes
* Identify unknown and modified indexes to drop. Unknown indexes are only dropped when `DropUnknownIndexes` is set to true at the product level OR when the unknown index is impacted by a column change
* Drop Referencing Foreign Keys When Dropping Unique Indexes
* Drop FullText Indexes Referencing Unique Indexes That Will Be Dropped
* Drop Unknown and Modified Indexes
* Fixup Modified Fillfactors. This is only done when `UpdateFillFactor` is set to true in the template definition.
* Identify Statistics To Drop Based On Column Changes
* Drop Statistics Referencing Modified Columns
* Identify Foreign Keys To Drop Based On Column Changes
* Drop Foreign Keys Referencing Modified Columns
* Identify Defaults To Drop Based On Column Changes
* Drop Defaults Referencing Modified Columns
* Identify Check Constraints To Drop Based On Column Changes
* Drop Check Constraints Referencing Modified Columns
* Drop Modified Computed Columns
* Drop Columns No Longer Part of The Product Definition
* Add New Tables
* Add missing ProductName extended property to tables
* Add New Physical Columns
* Detect Default Changes
* Drop Modified Defaults
* Collect Existing Foreign Keys
* Detect Foreign Key Changes
* Drop Modified Foreign Keys
* Collect Existing Statistics Definitions
* Detect Statistics Changes
* Drop Modified Statistics
* Collect Existing Check Constraints
* Detect Column Level Check Constraint Changes
* Detect Table Level Check Constraint Changes
* Drop Modified Check Constraints
* Alter Modified Columns
* Add New Computed Columns
* Identify Existing Clustered Index Conflicts
* Drop Conflicting Clustered Index
* Add Missing Indexes
* Add Missing Xml Indexes
* Turn on Temporal Tracking for tables defined as temporal
* Add missing ProductName extended property to indexes
* Add missing ProductName extended property to xml indexes
* Add Missing Statistics
* Add Missing Defaults
* Add Missing Check Constraints
* Add Missing Foreign Keys
* Drop Modified or Removed FullText Indexes
* Add Missing FullText Indexes

## Additional Resources

- **[[SchemaQuench Walkthrough]]**: A step-by-step guide for quenching the sample product.
- **[[SchemaTongs]]**: How to cast your metadata.
- **SchemaHammer**: An Enterprise only [IDE](https://github.com/Schema-Smith/SchemaSmithEnterpriseDemos/wiki/SchemaHammer) for editing your metadata.
- **[[DataTongs]]**: How to cast your seed data.
- **Configuration Settings Reference**: Explore the [configuration options](./appSettings.json) available in `appSettings.json`.
- **[[Product]] Definition Guide**: Understand how to structure your metadata into products.
- **[[Template]] Creation Tutorial**: Discover how to create templates for different environments.
- **Product Demos**: Known sample databases converted to our [metadata format](./SchemaSmithDemos).
