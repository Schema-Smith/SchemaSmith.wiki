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
    A[SchemaTongs: Extract Metadata] --> B[SchemaHammer: Edit & Revise Metadata]
    B --> C[SchemaQuench: Apply Metadata to Target Server]

    classDef tool fill:#1e2a38,stroke:#4fc3f7,stroke-width:2px,color:#ffffff;
    class C tool;
```

## Quick Start Guide

Follow these steps to get started with SchemaQuench:

1. **Extract Metadata with SchemaTongs**: Use SchemaTongs to extract your existing database schema into metadata files.
2. **Define Your Product**: Organize your metadata into a product structure that represents your application's domain.
3. **Create Templates**: Develop templates that define how your metadata should be applied to each database.
4. **Configure Settings**: Set up your `appSettings.json` file to specify connection strings, target environment, and other configurations.
5. **Run SchemaQuench**: Execute SchemaQuench from the command line to apply your metadata to the target server.

> [!TIP]
> Start by defining a small subset of your database objects. Gradually expand as you gain confidence, ensuring that each step is manageable and verifiable.

## Best Practices

- **Incremental Adoption**: Begin with non-critical objects to familiarize yourself with the tool's workflow.
- **Version Control Integration**: Keep your metadata files under source control to track changes and collaborate effectively.
- **Environment Segregation**: Use different configurations for development, staging, and production to prevent accidental deployments.
- **Regular Validation**: Periodically validate that the target databases match the desired state defined in your metadata.

## Additional Resources

- **SchemaTongs**: How to [cast](https://github.com/Schema-Smith/SchemaSmithyFree/wiki/SchemaTongs) your metadata.
- **SchemaHammer**: An [IDE](https://github.com/Schema-Smith/SchemaSmithyFree/wiki/SchemaHammer) for your metadata.
- **Configuration Settings Reference**: Explore the [configuration options](https://github.com/Schema-Smith/SchemaSmithyFree/wiki/appSettings.json) available in `appSettings.json`.
- **Product Definition Guide**: Understand how to [structure your metadata](https://github.com/Schema-Smith/SchemaSmithyFree/wiki/Product) into products.
- **Template Creation Tutorial**: Discover how to [create templates](https://github.com/Schema-Smith/SchemaSmithyFree/wiki/Template) for different environments.
- **Product Demos**: Known sample databases converted to our [metadata format](https://github.com/Schema-Smith/SchemaSmithDemos).
