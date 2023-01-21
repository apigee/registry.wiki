The [registry](https://github.com/apigee/registry/tree/main/cmd/registry) tool is a command-line tool for working with API registries based on the Registry API. Unless otherwise noted, all commands are hand-written and intended to provide higher-level (and more user-friendly) access to registry features, including opinions about recommended practices for storing and working with information in a registry.

`registry help` provides a list of subcommands and general help information.

# Configuration

Configuration of the `registry` tool is modeled on the [`gcloud config`](https://cloud.google.com/sdk/gcloud/reference/config) command and its subcommands. This is implemented as `registry config` and described in 
[Registry Tool Configuration](https://github.com/apigee/registry/wiki/Registry-Tool-Configuration) and
[auth/README.md](/apigee/registry/blob/main/auth/README.md).

# Viewing and modifying a registry

* Get contents of the registry with [registry get](https://github.com/apigee/registry/wiki/registry-get).
* Export registry contents with [registry export](https://github.com/apigee/registry/wiki/registry-export).
* Upload and add information with [registry apply](https://github.com/apigee/registry/wiki/registry-apply).

# Opinionated uploaders

For demonstration purposes, several opinionated uploaders are built into the `registry` tool.
These "bulk-upload" API descriptions from a variety of sources. For details of each, see the following subcommands of `registry upload`:
- Upload OpenAPI Descriptions with [registry upload openapi](/apigee/registry/wiki/registry-upload-openapi).
- Upload Protocol Buffer Descriptions with [registry upload protos](/apigee/registry/wiki/registry-upload-protos).
- Upload Google API Discovery Service Descriptions with [registry upload discovery](https://github.com/apigee/registry/wiki/registry-upload-discovery).

It is also possible to add information using direct calls to the methods of the Registry API. These can be made using subcommands of `registry rpc` (described below) as illustrated in [Uploading Information with the Registry API](https://github.com/apigee/registry/wiki/Uploading-Information-with-the-Registry-API).

# Analyzing APIs

The `registry` tool also includes some high-level analysis capabilities.
- [Checking APIs for Conformance to Style Guides](https://github.com/apigee/registry/wiki/Checking-APIs-for-Conformance-to-Style-Guides).

# Generated `rpc` Commands

The `registry` tool includes a collection of automatically-generated subcommands that provide direct access to all methods of the [Registry service](https://github.com/apigee/registry/blob/ef5b61a9c7b618c93557fb691930ee7bdd2da2e1/google/cloud/apigeeregistry/v1/registry_service.proto#L34). See [registry rpc](https://github.com/apigee/registry/wiki/registry-rpc) for details and applications.
