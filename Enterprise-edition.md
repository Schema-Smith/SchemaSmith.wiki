### Additional features for Enterprise licensees

|Tool|Feature|
| - | - |
|SchemaQuench||
||Schema files for json validation|
||Custom property support|
||[Threaded database updates](#threaded-database-updates)|
||[Script tokens[(#script-tokens) supported in all scripts|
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

The free version supports script token use within the sql scripting keys of the product.json and template.json files.  The enterprise edition allows you to reference any script token within any sql script.  When the scripts are processed, any token found will be substituted at runtime.
