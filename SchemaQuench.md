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
* Validate the existing table structures against the table json files and apply needed updates
* Apply any remaining object scripts that failed to apply before the table changes. We look again to resolve dependencies and finally report errors if any scripts failed to apply
* Apply any table data scripts which are located in the `TableData` Folder under each template. 
* Apply any `After` Migration scripts which are located in `MigrationScripts\After` under each template. 
* Stamp the template version if a script is provided in the template

## Additional Resources

- **[[SchemaQuench Walkthrough]]**: A step-by-step guide for quenching the sample product.
- **[[SchemaTongs]]**: How to cast your metadata.
- **SchemaHammer**: An Enterprise only [IDE](https://github.com/Schema-Smith/SchemaSmithEnterpriseDemos/wiki/SchemaHammer) for editing your metadata.
- **[[DataTongs]]**: How to cast your seed data.
- **Configuration Settings Reference**: Explore the [configuration options](./appSettings.json) available in `appSettings.json`.
- **[[Product]] Definition Guide**: Understand how to structure your metadata into products.
- **[[Template]] Creation Tutorial**: Discover how to create templates for different environments.
- **Product Demos**: Known sample databases converted to our [metadata format](./SchemaSmithDemos).
