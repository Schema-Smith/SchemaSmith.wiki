## Overview
**SchemaHammer** serves as your primary workspace for daily database schema development and refactoring.  While **SchemaTongs** initiates your metadata journey and **SchemaQuench** applies your defined schema to target environments, SchemaHammer functions as your IDE for continuous schema evolution.

## Key Features

- **Intuitive JSON Table Editing**: Modify table structures using a familiar treeview interface
- **SQL Syntax Highlighting**: Enhances readability for column defaults, expressions, and SQL fragments
- **Product and Template Definition Assistance**: Facilitates the creation and management of reusable schema components
- **Script Token Editing**: Customize and manage script tokens efficiently
- **Customizable Script Folders**: Organize scripts to suit your project's structure
- **Advanced Search Capabilities**: Quickly locate and navigate to schema elements
- **Live Object Application**: Apply changes to objects in real-time during editing
- **Custom Menu System**: Integrate your favorite source control tools, difference editors and more.

## Where SchemaHammer Fits
```mermaid
graph LR
    A[SchemaTongs: Extract Metadata] --> B[SchemaHammer: Edit & Revise Metadata]
    B --> C[SchemaQuench: Apply Metadata to Target Server]

    classDef tool fill:#1e2a38,stroke:#4fc3f7,stroke-width:2px,color:#ffffff;
    class B tool;
```

## Additional Resources

- **SchemaTongs**: How to [cast](https://github.com/Schema-Smith/SchemaSmithyFree/wiki/SchemaTongs) your metadata.
- **SchemaQuench**: Learn how to [quench](https://github.com/Schema-Smith/SchemaSmithyFree/wiki/SchemaQuench) your databases.
- **Defining Tables**: How [[tables|Defining Tables]] are defined.
- **Metadata Management**: How [[metadata]] is structured.
- **Script Tokens**: What is a [[Script Token|Script Tokens]]?
- **Templates**: What is a [[Template]]?
- **Product Demos**: Known sample databases converted to our [metadata format](https://github.com/Schema-Smith/SchemaSmithDemos).

SchemaHammer is available in the [[Enterprise edition]]. 