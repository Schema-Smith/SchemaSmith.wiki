# Welcome to SchemaSmithy

**Shape. Strengthen. Succeed.**

SchemaSmithy is a suite of opinionated, metadata-driven tools that treat **SQL Server schema** like source code—so your database can be versioned, automated, and deployed just like the rest of your tech stack.  For those who want to jump right in, see our [[Getting Started]] page or visit our [YouTube channel](https://www.youtube.com/@SchemaSmith) to help you learn more.


## Why SchemaSmithy?

Instead of fragile migration scripts and guesswork, SchemaSmithy gives you:
- Schema as code - Clear and concise metadata ready for source control and devops
- Extract your existing schema and data with easy to use tooling
- Most table changes require no scripting
- Run once to update your server rather than one DB at a time
- Define databases via templates similar to OO principles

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

