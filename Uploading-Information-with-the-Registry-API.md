The Registry API includes low-level methods that can be used to directly add information to a registry.
These are illustrated below with `registry rpc` subcommands that make direct calls to the
methods of the [Registry Service](https://github.com/apigee/registry/blob/ef5b61a9c7b618c93557fb691930ee7bdd2da2e1/google/cloud/apigeeregistry/v1/registry_service.proto#L34).

```
registry rpc create-api \
  --api_id petstore \
  --parent projects/$PROJECT/locations/global \
  --json

registry rpc create-api-version \
  --api_version_id 1.0.0 \
  --parent projects/$PROJECT/locations/global/apis/petstore \
  --json

registry rpc create-api-spec \
  --api_spec_id openapi \
  --parent projects/$PROJECT/locations/global/apis/petstore/versions/1.0.0 \
  --api_spec.contents `xxd -c 10000 -p petstore.yaml` \
  --api_spec.filename "petstore.yaml" \
  --api_spec.mime_type "application/x.openapi?version=3" \
  --json

registry rpc list-api-specs \
  --parent projects/$PROJECT/locations/global/apis/-/versions/- \
  --json

registry rpc get-api-spec \
  --name projects/$PROJECT/locations/global/apis/petstore/versions/1.0.0/specs/openapi \
  --json

registry rpc get-api-spec-contents \
  --name projects/$PROJECT/locations/global/apis/petstore/versions/1.0.0/specs/openapi \
  --json | jq .data -r | base64 -d
```