### What is SchemaQuench

`SchemaQuench` is an opinionated, state based, database migration tool. Similar in concept to HashiCorp's Terraform, `SchemaQuench` takes the desired end state for a set of databases in the form of [[metadata]] and transforms whatever server it is applied to making it match that state.  We call this process of applying your metadata to a physical server `quenching`.  

### Quick start

1. Extract your metadata with [[SchemaTongs]]
2. Define your [[Product]]
3. Define each [[Template]]
4. Configure your [[appSettings.json]] file
5. Run `SchemaQuench` from the command line against a development server you want to see update.

> [!TIP]
> Try defining just a handful of objects to begin with.  You can incrementally introduce objects to your environment until your have gotten everything under source control and feel comfortable with the process.  `SchemaQuench` does not attempt to manage objects it does not know about.