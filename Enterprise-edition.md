### Additional features for Enterprise licensees

|Tool|Feature|
| - | - |
|SchemaQuench||
||Schema files for json validation|
||Custom property support|
||[Threaded database updates](#threaded-database-updates)|
||Script tokens supported in all scripts|
||Query tokens|
||File tokens|
||Customizable Product and Template Script folders|
||Secondary Server Support|
||Support for index only templates|
||Hooks for custom table drop/restore processes|
|SchemaHammer||
||UI for maintaining, refactoring and applying metadata in development|

### Threaded database updates

If a template defines multiple databases, each of those updates occur in a thread.  This is defined in the configuration file in the option `MaxThreads`, the default is 10.

### Script tokens
