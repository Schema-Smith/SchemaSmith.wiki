## Overview
**SchemaQuench** is a state-based, opinionated database migration tool inspired by infrastructure-as-code tools such as HashiCorp Terraform. It enables you to define the desired end state of your SQL Server databases using metadata, then applies these definitions to target servers, ensuring consistency and repeatability across environments. We refer to this process as **quenching**.

## Why Choose SchemaQuench?
Traditional migration scripts, which track changes over time, can become cumbersome and error-prone, particularly in complex environments. SchemaQuench adopts a declarative approach: you specify your intended final state rather than managing change sequences. This offers several benefits:
- **Consistency**: Ensures your database schema aligns with the defined metadata, reducing discrepancies across environments.
- **Simplified Version Control**: Treats your database schema as code, making it easier to track, review, and audit changes.
- **Enhanced Automation**: Seamlessly integrates into CI/CD pipelines for automated deployments.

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
1. **Extract Metadata with SchemaTongs**: Use SchemaTongs to cast your existing database schema into metadata files.
1. **Define Your Product**: Edit the `product.json` to include the correct server identification, version validation, and version stamping for your domain. Add any needed [[Script Tokens]]. Verify the `TemplateOrder` contains all your templates in the order they need to be quenched.
1. **Define Your Templates**: Edit each `template.json` to find the correct database(s) to apply against, along with version validation and stamping scripts.
1. **Configure Settings**: Set up `appSettings.json` to include connection details, target server, and additional configurations.
1. **Run SchemaQuench**: Execute SchemaQuench from the command line to apply metadata to the target server.

You can use [[Command Line Options]] to specify log location or an alternate config file.

> [!TIP]
> Start with a small subset of database objects. As you grow in confidence, gradually expand—ensuring each step is manageable and verifiable.

## Best Practices
- **Incremental Adoption**: Begin with non-critical objects to become familiar with the workflow.
- **Version Control Integration**: Keep your metadata files under source control for effective collaboration and change tracking.
- **Environment Segregation**: Use different configurations for development, staging, and production to prevent accidental deployments.
- **Regular Validation**: Periodically verify that target databases match the desired state outlined in your metadata.

## Forge Deeper With An Example

Say you are widening a column from `VARCHAR(5)` to `VARCHAR(10)`.  On the surface, that is a simple alter table script, however what if that column participates in:

- a check constraint
- an index
- a foreign key
- a full text index

In that case, you have to drop those constructs, make your change and then put them back on.  That is a lot of bookkeeping for a simple change.  Why bother?  SchemaQuench can handle all of that for you.  You widen the column in the table's json, SchemaQuench handles the dependencies.  For more details about the quenching process see [[Forge Deeper with SchemaQuench]].

> [!NOTE]
> We now support renaming tables and columns.  See [[Defining Tables]] for more details.


## Additional Resources

- **[[SchemaQuench Walkthrough]]**: A step-by-step guide for quenching the sample product.
- **[[SchemaTongs]]**: How to cast your metadata.
- **SchemaHammer**: An Enterprise only [IDE](https://github.com/Schema-Smith/SchemaSmithEnterpriseDemos/wiki/SchemaHammer) for editing your metadata.
- **[[DataTongs]]**: How to cast your seed data.
- **Configuration Settings Reference**: Explore the [configuration options](./appSettings.json) available in `appSettings.json`.
- **[[Product]] Definition Guide**: Understand how to structure your metadata into products.
- **[[Template]] Creation Tutorial**: Discover how to create templates for different environments.
- **Product Demos**: Known sample databases converted to our [metadata format](./SchemaSmithDemos).
