`FieldSet` artifacts allow groups of values to be stored in a registry and displayed in user interfaces like [API Hub](https://cloud.google.com/apigee/docs/api-hub/what-is-api-hub) and the [Registry Viewer](https://github.com/apigee/registry-viewer).

`FieldSet` artifacts are defined in [fields.proto](https://github.com/apigee/registry/blob/main/google/cloud/apigeeregistry/v1/apihub/fields.proto).
`FieldSet` artifacts can be associated with any resource (project, api, version, spec, or deployment) and are generally for storing raw values only. Contents of `FieldSets` are described in `FieldSetDefinition` artifacts, also described in [fields.proto](https://github.com/apigee/registry/blob/main/google/cloud/apigeeregistry/v1/apihub/fields.proto). `FieldSetDefinition` artifacts are typically stored at the project level.

Here is a sample `FieldSet`, described with [Registry YAML]():
```
apiVersion: apigeeregistry/v1
kind: FieldSet
metadata:
  parent: apis/acme.com
  name: support
data:
  definitionName: projects/menagerie/locations/global/artifacts/support
  values:
    email: "apiteam@acme.com"
    portal: "[Acme Developer Support](https://developer.acme.com/support)"
```

The associated `FieldSetDefinition` is here:
```
apiVersion: apigeeregistry/v1
kind: FieldSetDefinition
metadata:
  name: support
data:
  displayName: Support
  description: Look here to find support for this API.
  fields:
    - id: portal
      displayName: Developer Portal
      description: API documentation and access to developer tokens
    - id: email
      displayName: Support Email
      description: Contact the API support team
    - id: postman
      displayName: Postman
      description: Try this API with Postman!
```