The `registry apply` subcommand allows information to be uploaded to the registry from [Registry YAML](https://github.com/apigee/registry/wiki/Registry-YAML).

This was originally described in [#450](https://github.com/apigee/registry/issues/450). Additional ideas for extension are in [#771](https://github.com/apigee/registry/issues/771). Sample YAML files with instructions are in [github.com/apigee/registry-experimental/samples](/apigee/registry-experimental/tree/main/samples).

## CLI Commands for Uploading and Downloading Registry Resources

Support for YAML import and export is built into the `registry` tool.

```
// Import a single resource file.
registry apply -f <resource.yaml> --parent <parent>

// Import a directory of resource files.
// Since -R is specified, recursively include the contents of any subdirectories.
registry apply -f <directory of resources> -R --parent <parent>

// Get a resource as YAML
// If an individual resource is provided, return the body of that resource's YAML.
// If a project is provided, export the registry into our recommended structure.
// By default, child resources will be written to individual files.
// If the --nested option is provided, child resources will be nested into parents.
registry export <resource>
```
