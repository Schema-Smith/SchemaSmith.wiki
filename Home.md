### Welcome to SchemaSmithy

For too long, sql code has been a second class citizen in the software development industry.  It is our goal to fix this and make sql code just like *any other code*.

SchemaSmithy is a collection of metadata `extraction`, `editing` and `database update` tools.  This toolset enables developers and DBAs to control the full lifecycle of their sql server code base.

1. Extraction is accomplished through the use of [[SchemaTongs]].  
2. Editing, can be done in any text editor or via our SQL IDE, `SchemaHammer` available in the [[Enterprise edition]].  
3. Database updating or `quenching` completes the cycle with [[SchemaQuench]].

This code first mindset is grounded in a simple yet powerful state based, opinionated framework.

### Why not just use typical migration scripts to maintain a server?
Migrations show the evolution of a database over time. While that may be fine for seeing how a database has progressed, you can not tell what the current state of that database is at this very moment. That is where a state based approach is superior.

The state of your metadata repository at the time of your last release is an exact representation of what your server should be. Going with this approach, treats your sql server code like any other production code, guaranteeing that they are always in sync.

Keeping the metadata under source control also gives you the ability to easily see the state of the schema from build to build or release to release. Migration scripts require opening each one in sequence to see the changes which is much harder. You have to track down all the scripts that reference an object and look at the definition or changes in each to figure out the final state. With schema checked in like code you can easily diff the changes between commits on a per object bases. You can see who changed each one and why much more simply.

### More that just a database migration
SchemaQuench allows you to define your [product](https://github.com/Schema-Smith/SchemaSmithyFree/wiki/Product) domain, describing in code whatever logic you may have about how to navigate your environment. This method allows you to colocate products within the same server or database but at the same time, clearly define ownership. Doing so takes away the burden of walking each environment and having to write custom logic to discover every database making up an environment.