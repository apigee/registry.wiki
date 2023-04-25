We've create a couple of unpublished Github actions to help with Github workflow integrations:

* setup-registry - ensures registry CLI is installed and configured
* registry-check - runs `registry check` and emits an appropriate report to the workflow and exit code


# Example workflow using a local registry service

```
    services:
      local-registry:
        image: ghcr.io/apigee/registry-server:main
        env:
          REGISTRY_LOGGING_LEVEL: debug
        ports:
          - 8080:8080
    steps:
    - uses: actions/checkout@v3
    - name: Configure local Registry
      uses: apigee/registry/.github/actions/setup-registry@main
      with:
        name: local
        address: localhost:8080
        insecure: true
        project: test
    - name: Create a project
      run: registry rpc admin create-project --project_id test
    - name: Apply an entity into the registry
      run: registry apply -f some-entity-file.yaml
    - name: Run registry check
      uses: apigee/registry/.github/actions/registry-check@main
      with:
        pattern: projects/test
        error-level: WARNING
```

For more details on settings:
* https://github.com/apigee/registry/blob/main/.github/actions/setup-registry/action.yml
* https://github.com/apigee/registry/blob/main/.github/actions/registry-check/action.yml