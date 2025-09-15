### What can be configured

| Setting | Value |
| :--- | :--- |
| SchemaPackagePath | The path to the root of the product repository/package.  SchemaQuench requires the repository to be placed in a location where the files can be loaded by the executable. The location will contain the `Product.json` and the folders for templates and other files. This can be a folder or a zip file containing the package contents. |
| Target:Server | The server to connect to. |
| Target:User | The sql user to authenticate as.  Leave blank for windows authentication. |
| Target:Password | The sql user password.  Leave blank for windows authentication. |
| WhatIfONLY | Default false.  When true a `what if` run is done that shows the changes that are detected and what would be applied if allowed to.  This run may not be accurate if there are dependencies upon other actions that have not been applied. |

After the appSettings file is loaded, environment variables are applied.  The above settings can be set via setx commands or standard windows environment variables using the prefix `SmithySettings_`.  You can even override various production configuration, such as setting [[Script Tokens]].  See the [docker-compose.yml](https://github.com/Schema-Smith/SchemaSmithyFree/blob/main/docker-compose.yml) for an example of this usage.
