The [registry](https://github.com/apigee/registry/tree/main/cmd/registry) tool is a command-line tool for working with API registries based on the Registry API. Unless otherwise noted, all commands are hand-written and intended to provide higher-level (and more user-friendly) access to registry features, including opinions about recommended practices for storing and working with information in a registry.

`registry help` provides a list of subcommands and general help information.

# Configuration

Configuration of the `registry` tool is modeled on the [`gcloud config`](https://cloud.google.com/sdk/gcloud/reference/config) command and its subcommands. This is implemented as `registry config` and described in 
[Registry Tool Configuration](https://github.com/apigee/registry/wiki/Registry-Tool-Configuration) and
[auth/README.md](/apigee/registry/blob/main/auth/README.md).

# Important `registry` commands

## Getting contents of the registry with `registry get`

Modeled on `kubectl get`, `registry get` allows command-line users to list and read contents of the registry.

`registry get PATTERN` returns a list of all resources with names matching PATTERN, and by default just the names are returned.
If the `-o yaml` option is added, results are returned in a YAML format that can be used to reimport information into the registry.
If the `-o contents` option is instead added, the raw contents fields of resources with contents (specs and artifacts) are returned.
Note that `-o contents` requires that `PATTERN` match a single resource.

The following examples assume that a project named `favs` exists and that the `registry` tool is configured to point to it with `registry config set registry.project favs`:

```
$ registry get apis
projects/favs/locations/global/apis/translate
projects/favs/locations/global/apis/wordnik.com

$ registry get apis/-/versions
projects/favs/locations/global/apis/translate/versions/v2
projects/favs/locations/global/apis/translate/versions/v3
projects/favs/locations/global/apis/translate/versions/v3beta1
projects/favs/locations/global/apis/wordnik.com/versions/4.0

$ registry get apis/-/versions/-/specs
projects/favs/locations/global/apis/translate/versions/v2/specs/discovery
projects/favs/locations/global/apis/translate/versions/v3/specs/discovery
projects/favs/locations/global/apis/translate/versions/v3/specs/google-cloud-translate-v3
projects/favs/locations/global/apis/translate/versions/v3beta1/specs/discovery
projects/favs/locations/global/apis/translate/versions/v3beta1/specs/google-cloud-translate-v3beta1
projects/favs/locations/global/apis/wordnik.com/versions/4.0/specs/openapi

$ registry get apis/wordnik.com/versions/4.0/specs/openapi -o yaml
apiVersion: apigeeregistry/v1
kind: Spec
metadata:
  name: openapi
  parent: apis/wordnik.com/versions/4.0
data:
  filename: openapi.yaml
  mimeType: application/x.openapi+gzip;version=3
  sourceURI: https://github.com/APIs-guru/openapi-directory/blob/906e7005dfc89eb68faed21521e328e6ba16b291/APIs/wordnik.com/4.0/openapi.yaml

$ registry get apis/wordnik.com/versions/4.0/specs/openapi -o contents | head -7
openapi: 3.0.0
servers:
  - url: https://api.wordnik.com/v4
info:
  description: Wordnik is the worlds biggest online English dictionary, by number of words
  title: Wordnik
  version: "4.0"
```

## Exporting registry contents with `registry export`

`registry export` takes the same `PATTERN` values as `registry get`, but instead of writing the results to `stdout`,
it writes them into a directory structure that matches the registry hierarchy. This allows registries to be exported
and inspected in more detailed ways that allow fine-grained modifications and updates to individual resources.

The following `registry export` invocation exports the entire contents of `projects/favs`:

```
$ registry export projects/favs
  INFO[0000] Exported projects/favs/locations/global/apis/translate uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/wordnik.com uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/artifacts/summary uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/translate/versions/v3beta1 uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/translate/versions/v3 uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/translate/versions/v2 uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/wordnik.com/versions/4.0 uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/artifacts/taxonomies uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/translate/versions/v3beta1/specs/google-cloud-translate-v3beta1 uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/translate/versions/v3/specs/discovery uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/translate/versions/v3/specs/google-cloud-translate-v3 uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/translate/versions/v3beta1/specs/discovery uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/wordnik.com/versions/4.0/specs/openapi uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/translate/versions/v2/specs/discovery uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/translate/versions/v3/specs/discovery@90388ad2/artifacts/complexity uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/translate/versions/v3/specs/google-cloud-translate-v3@ea6773ad/artifacts/complexity uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/translate/versions/v3beta1/specs/google-cloud-translate-v3beta1@36cc846e/artifacts/complexity uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/translate/versions/v3beta1/specs/discovery@adbacbd6/artifacts/complexity uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/translate/versions/v2/specs/discovery@8d1f599c/artifacts/vocabulary uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/translate/versions/v2/specs/discovery@8d1f599c/artifacts/complexity uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/wordnik.com/versions/4.0/specs/openapi@e18896ce/artifacts/complexity uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/translate/versions/v3/specs/discovery@90388ad2/artifacts/vocabulary uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/translate/versions/v3beta1/specs/discovery@adbacbd6/artifacts/vocabulary uid=b3ea01ea
  INFO[0000] Exported projects/favs/locations/global/apis/wordnik.com/versions/4.0/specs/openapi@e18896ce/artifacts/vocabulary uid=b3ea01ea

$ find favs
favs
favs/artifacts
favs/artifacts/summary.yaml
favs/artifacts/taxonomies.yaml
favs/apis
favs/apis/wordnik.com
favs/apis/wordnik.com/versions
favs/apis/wordnik.com/versions/4.0
favs/apis/wordnik.com/versions/4.0/specs
favs/apis/wordnik.com/versions/4.0/specs/openapi
favs/apis/wordnik.com/versions/4.0/specs/openapi/artifacts
favs/apis/wordnik.com/versions/4.0/specs/openapi/artifacts/vocabulary.yaml
favs/apis/wordnik.com/versions/4.0/specs/openapi/artifacts/complexity.yaml
favs/apis/wordnik.com/versions/4.0/specs/openapi/openapi.yaml
favs/apis/wordnik.com/versions/4.0/specs/openapi/info.yaml
favs/apis/wordnik.com/versions/4.0/info.yaml
favs/apis/wordnik.com/info.yaml
favs/apis/translate
favs/apis/translate/versions
favs/apis/translate/versions/v3beta1
favs/apis/translate/versions/v3beta1/specs
favs/apis/translate/versions/v3beta1/specs/discovery
favs/apis/translate/versions/v3beta1/specs/discovery/artifacts
favs/apis/translate/versions/v3beta1/specs/discovery/artifacts/vocabulary.yaml
favs/apis/translate/versions/v3beta1/specs/discovery/artifacts/complexity.yaml
favs/apis/translate/versions/v3beta1/specs/discovery/discovery.json
favs/apis/translate/versions/v3beta1/specs/discovery/info.yaml
favs/apis/translate/versions/v3beta1/specs/google-cloud-translate-v3beta1
favs/apis/translate/versions/v3beta1/specs/google-cloud-translate-v3beta1/google-cloud-translate-v3beta1.zip
favs/apis/translate/versions/v3beta1/specs/google-cloud-translate-v3beta1/artifacts
favs/apis/translate/versions/v3beta1/specs/google-cloud-translate-v3beta1/artifacts/complexity.yaml
favs/apis/translate/versions/v3beta1/specs/google-cloud-translate-v3beta1/info.yaml
favs/apis/translate/versions/v3beta1/info.yaml
favs/apis/translate/versions/v3
favs/apis/translate/versions/v3/specs
favs/apis/translate/versions/v3/specs/discovery
favs/apis/translate/versions/v3/specs/discovery/artifacts
favs/apis/translate/versions/v3/specs/discovery/artifacts/vocabulary.yaml
favs/apis/translate/versions/v3/specs/discovery/artifacts/complexity.yaml
favs/apis/translate/versions/v3/specs/discovery/discovery.json
favs/apis/translate/versions/v3/specs/discovery/info.yaml
favs/apis/translate/versions/v3/specs/google-cloud-translate-v3
favs/apis/translate/versions/v3/specs/google-cloud-translate-v3/artifacts
favs/apis/translate/versions/v3/specs/google-cloud-translate-v3/artifacts/complexity.yaml
favs/apis/translate/versions/v3/specs/google-cloud-translate-v3/google-cloud-translate-v3.zip
favs/apis/translate/versions/v3/specs/google-cloud-translate-v3/info.yaml
favs/apis/translate/versions/v3/info.yaml
favs/apis/translate/versions/v2
favs/apis/translate/versions/v2/specs
favs/apis/translate/versions/v2/specs/discovery
favs/apis/translate/versions/v2/specs/discovery/artifacts
favs/apis/translate/versions/v2/specs/discovery/artifacts/vocabulary.yaml
favs/apis/translate/versions/v2/specs/discovery/artifacts/complexity.yaml
favs/apis/translate/versions/v2/specs/discovery/discovery.json
favs/apis/translate/versions/v2/specs/discovery/info.yaml
favs/apis/translate/versions/v2/info.yaml
favs/apis/translate/info.yaml
```

It's also possible to export subsets of the registry. Exported resources are written into the same directory structure illustrated above.

```
$ registry export projects/favs/locations/global/apis/-/versions/-/specs/-/artifacts/vocabulary
  INFO[0000] Exported projects/favs/locations/global/apis/translate/versions/v2/specs/discovery@8d1f599c/artifacts/vocabulary uid=aaeeb302
  INFO[0000] Exported projects/favs/locations/global/apis/translate/versions/v3/specs/discovery@90388ad2/artifacts/vocabulary uid=aaeeb302
  INFO[0000] Exported projects/favs/locations/global/apis/wordnik.com/versions/4.0/specs/openapi@e18896ce/artifacts/vocabulary uid=aaeeb302
  INFO[0000] Exported projects/favs/locations/global/apis/translate/versions/v3beta1/specs/discovery@adbacbd6/artifacts/vocabulary uid=aaeeb302
tim@mccarthy:~/exports$ find favs
favs
favs/apis
favs/apis/wordnik.com
favs/apis/wordnik.com/versions
favs/apis/wordnik.com/versions/4.0
favs/apis/wordnik.com/versions/4.0/specs
favs/apis/wordnik.com/versions/4.0/specs/openapi
favs/apis/wordnik.com/versions/4.0/specs/openapi/artifacts
favs/apis/wordnik.com/versions/4.0/specs/openapi/artifacts/vocabulary.yaml
favs/apis/translate
favs/apis/translate/versions
favs/apis/translate/versions/v3beta1
favs/apis/translate/versions/v3beta1/specs
favs/apis/translate/versions/v3beta1/specs/discovery
favs/apis/translate/versions/v3beta1/specs/discovery/artifacts
favs/apis/translate/versions/v3beta1/specs/discovery/artifacts/vocabulary.yaml
favs/apis/translate/versions/v3
favs/apis/translate/versions/v3/specs
favs/apis/translate/versions/v3/specs/discovery
favs/apis/translate/versions/v3/specs/discovery/artifacts
favs/apis/translate/versions/v3/specs/discovery/artifacts/vocabulary.yaml
favs/apis/translate/versions/v2
favs/apis/translate/versions/v2/specs
favs/apis/translate/versions/v2/specs/discovery
favs/apis/translate/versions/v2/specs/discovery/artifacts
favs/apis/translate/versions/v2/specs/discovery/artifacts/vocabulary.yaml
```

# [Uploading Information with `registry apply`](https://github.com/apigee/registry/wiki/Uploading-Information-with-registry-apply)

# Uploading API descriptions

For demonstration purposes, several opinionated uploaders are built into the `registry` tool.
These "bulk-upload" API descriptions from three primary sources. For details of each, see the following:
- [Uploading OpenAPI Descriptions](/apigee/registry/wiki/Uploading-OpenAPI-Descriptions).
- [Uploading Protocol Buffer Descriptions](/apigee/registry/wiki/Uploading-Protocol-Buffer-Descriptions).
- [Uploading Google API Discovery Service Descriptions](https://github.com/apigee/registry/wiki/Uploading-Google-API-Discovery-Service-Descriptions).

For more general usage, the `registry apply` command provides structured uploads in a style that should be familiar to `kubectl` users. For details, see [Uploading Information with `registry apply`](https://github.com/apigee/registry/wiki/Uploading-Information-with-registry-apply).

It is also possible to add information using direct calls to the methods of the Registry API. These can be made using subcommands of `registry rpc` as illustrated in [Uploading Information with the Registry API](https://github.com/apigee/registry/wiki/Uploading-Information-with-the-Registry-API).

# Analyzing APIs

The `registry` tool also includes some high-level analysis capabilities.
- [Checking APIs for Conformance to Style Guides](https://github.com/apigee/registry/wiki/Checking-APIs-for-Conformance-to-Style-Guides).


# `rpc` Commands (Generated)

All commands under the `rpc` subcommand are automatically-generated by [protoc-gen-go_cli](https://github.com/googleapis/gapic-generator-go/tree/main/cmd/protoc-gen-go_cli). They provide direct access to all methods of the [Registry service](https://github.com/apigee/registry/blob/ef5b61a9c7b618c93557fb691930ee7bdd2da2e1/google/cloud/apigeeregistry/v1/registry_service.proto#L34). Run `registry help rpc` for a full list of these commands and `registry help rpc SUBCOMMAND` for help on any subcommand.
