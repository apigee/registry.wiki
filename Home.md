Welcome to the registry wiki! This is home for documentation of new features, work-in-progress, and discussion of general project goals.

# Discussion

* [Analyzing APIs at Scale](/apigee/registry/wiki/analyzing-apis-at-scale): Why do we need an API registry?
* [Analyzing APIs in Public API Collections](/apigee/registry/wiki/Analyzing-APIs-in-Public-API-Collections): Where can we find collections of API descriptions?

# Project Repos

* [apigee/registry](https://github.com/apigee/registry) is the main project repository. It contains the `registry-server` API server and the `registry` command-line tool.

* [apigee/registry-experimental](https://github.com/apigee/registry-experimental) contains experimental projects based on the registry. These include:
  * `registry-experimental`, a similar command-line tool to `registry` that contains experimental subcommands.
  * `registry-graphql`, a demonstration of a GraphQL API based on the Registry API.
  * `apigee-export`, a command-line tool to pull information from an Apigee instance into registry deployment resources.

  For more, see the [cmd](https://github.com/apigee/registry-experimental/tree/main/cmd) directory.

* [apigee/registry-viewer](https://github.com/apigee/registry-viewer) contains an experimental viewer for a registry, written using [Flutter](https://flutter.io).

* [apigee/apigee-registry-maven-plugin](https://github.com/apigee/apigee-registry-maven-plugin) contains a Maven plugin that can be used to upload API information to a registry.