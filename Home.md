# Welcome to SchemaSmithy

**Shape. Strengthen. Succeed.**

SchemaSmithy is a suite of opinionated, metadata-driven tools that treat **SQL Server schema** like source code—so your database can be versioned, automated, and deployed just like the rest of your tech stack.  For those who want to jump right in, see our [[Getting Started]] page or visit our [YouTube channel](https://www.youtube.com/@SchemaSmith) to help you learn more.


## Why SchemaSmithy?

#### Most [table changes](./Defining-tables) require no scripting
Widening a column requires any check constraint, index, or foreign key containing that column to be dropped before it can be modified. Then you have to put it all back on. SchemaQuench can handle all of that for you. You widen the column in the table's json, SchemaQuench handles the dependencies.

#### Schema as code
True state-based database migrations. Your metadata [repository](./Examining-The-Product-Repository-Structure) defines the exact end state of your server at each release. This means your SQL Server schema is always in sync with your source control. You gain full traceability, the ability to diff per-object changes between builds, and gain a clear history of what changed, when and why.

#### Easily [Extract Your Schema](./Getting-started)
Use SchemaTongs to connect to a SQL Server database and it will extract your metadata representing the current state of that database: tables, procedures, views, etc. This metadata becomes the raw material that feeds into the SchemaSmith toolchain for shaping and deploying your desired state across environments.

#### Database [Templates](./Template)
A template is a metadata representation of a database. Conceptually, in object-oriented terms, a template is a class and a database is an instance. By defining a template, you are precisely defining what every database of that type should look like. This enables true state-based deployment.

#### Run Once Deployments
By defining your product entry point and defining the order your database templates should be updated you can define once and deploy everywhere: automating multi-database updates with a single click.

#### CI/CD Friendly 
Your metadata repository is all [[SchemaQuench]] requires to apply updates. True XCOPY deployment and a commandline run of SchemaQuench makes automation a breeze. Works with what you already use: TeamCity, Azure DevOps, GitHub Actions, Jenkins, Concourse, Octopus Deploy, Harness, and more.

---

## Core Components

| Tool             | Role                                                                                     |
| -----------------| ---------------------------------------------------------------------------------------- |
| [[SchemaTongs]]  | Extracts schema metadata from SQL Server.                                                |
| SchemaHammer     | Edit and refactor metadata in a structured UI (available in the [Enterprise Edition](https://github.com/Schema-Smith/SchemaSmithEnterpriseDemos/wiki)). |
| [[SchemaQuench]] | Applies metadata to target servers with precision.                                       |
| [[DataTongs]]    | Extracts data from SQL Server.  |

---

## Why Not Migrations?

Migration scripts tell the story of how your schema evolved, but they don’t tell you what it looks like *right now*. SchemaSmithy is **state-based**—your metadata repository defines the exact end state of your server at each release.

This means your SQL Server schema is always in sync with your source control. You gain full traceability, the ability to diff per-object changes between builds, and a clear history of *what changed*, *when*, and *why*.

Contrast that with traditional migrations, which require manually piecing together changes across multiple files to understand the final structure. With SchemaSmithy, the current state is always explicit.

---

## Define Product Boundaries

Use SchemaSmithy to:

- Get control of your schema through Git-friendly workflows and full version control.
- Easily model multiple applications or teams in a single server.
- Create DevOps-ready deployments for CI/CD.
- Discover schema-as-code clarity with editable metadata.
- Keep each domain isolated in its own metadata repository.
- Deploy different products at their own cadence depending on their rate of change.

---

## Additional Resources

- [[Defining Tables]]
- [[Metadata]]
- [Product Structure](./Examining-The-Product-Repository-Structure)
- [[Product]]
- [[Template]]
- [[Script Tokens]]
- [[Migration Scripts]]
- [[Tutorials]]
- [Enterprise Features](https://github.com/Schema-Smith/SchemaSmithEnterpriseDemos/wiki/Enterprise-Features)

## Supported MSSQL Versions
We currently support SQL Server 2016 and higher with compatibility level of 130 or higher on the affected databases.
NOTE: Data type usage and your own scripts will also need to conform to the version(s) you plan to deploy against

---

## Download the latest binaries

| Product | Platform |
| --- | --- |
| SchemaTongs | [.Net Core 9.0 MSI](https://github.com/Schema-Smith/SchemaSmithyFree/releases/latest/download/SetupSchemaTongs-net9.0.msi) |
| | [Framework 4.8.1 MSI](https://github.com/Schema-Smith/SchemaSmithyFree/releases/latest/download/SetupSchemaTongs-net481.msi) |
| | [.Net Core 9.0 zip](https://github.com/Schema-Smith/SchemaSmithyFree/releases/latest/download/SchemaTongs-net9.0.zip) |
| | [Framework 4.8.1 zip](https://github.com/Schema-Smith/SchemaSmithyFree/releases/latest/download/SchemaTongs-net481.zip) |
| | `choco install schematongs-dotnetcore9` |
| | `choco install schematongs-netfx481` |
| SchemaHammer | **Demo** [.Net Core Windows 9.0 MSI](https://github.com/Schema-Smith/SchemaSmithEnterpriseDemos/releases/latest/download/SchemaHammer-net9.0-windows-Demo.zip) |
| SchemaQuench | [.Net Core 9.0 MSI](https://github.com/Schema-Smith/SchemaSmithyFree/releases/latest/download/SetupSchemaQuench-net9.0.msi) |
| | [Framework 4.8.1 MSI](https://github.com/Schema-Smith/SchemaSmithyFree/releases/latest/download/SetupSchemaQuench-net481.msi) |
| | [.Net Core 9.0 zip](https://github.com/Schema-Smith/SchemaSmithyFree/releases/latest/download/SchemaQuench-net9.0.zip) |
| | [Framework 4.8.1 zip](https://github.com/Schema-Smith/SchemaSmithyFree/releases/latest/download/SchemaQuench-net481.zip) |
| | `choco install schemaquench-dotnetcore9` |
| | `choco install schemaquench-netfx481` |
| DataTongs | [.Net Core 9.0 MSI](https://github.com/Schema-Smith/SchemaSmithyFree/releases/latest/download/SetupDataTongs-net9.0.msi) |
| | [Framework 4.8.1 MSI](https://github.com/Schema-Smith/SchemaSmithyFree/releases/latest/download/SetupDataTongs-net481.msi) |
| | [.Net Core 9.0 zip](https://github.com/Schema-Smith/SchemaSmithyFree/releases/latest/download/DataTongs-net9.0.zip) |
| | [Framework 4.8.1 zip](https://github.com/Schema-Smith/SchemaSmithyFree/releases/latest/download/DataTongs-net481.zip) |
| | `choco install datatongs-dotnetcore9` |
| | `choco install datatongs-netfx481` |

