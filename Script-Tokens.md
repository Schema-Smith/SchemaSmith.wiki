### What is a script token?

A script token is a key/value pair where the key can be referenced surrounded with `{{` `}}` pairs and the value will be substituted in its location.  Script tokens allow you to variablize concepts and defer defining them until runtime.  They are defined in the [[product.json|product]] in the `ScriptTokens` key and can be used within it and any [[template.json|template]] definition.  There two tokens that are defined for you by the system: 

* `ProductName` is set to whatever name you give your product.
* `TemplateName` is set to the name of the current template being quenched.  Only available at the template scope. 

If you were to define the following token in your product json
```json
{
    "ScriptTokens": {
        "ReleaseVersion": "1.0.0"
    }
}
```

You could refer to the ReleaseVersion in your [[template]] definition to insert the current version of your software into some key value table.

```json
{
  "VersionStampScript": "INSERT ProductVersions(Product, Version) VALUES( '{{ProductName}}', '{{ReleaseVersion}}')"
}
```

> [!TIP]
> Product level script tokens can be overridden via [[appSettings or environment variables|appSettings.json]].

The [[enterprise edition]] of SchemaQuench expands on this concept and adds several powerful features with the addition of [[query|Enterprise-edition#query-tokens]] and [[file|Enterprise-edition#file-tokens]] tokens, as well as greatly expanding where tokens can be used.