`registry delete` allows command-line users to delete contents of a registry.

`registry delete PATTERN` will delete all resources with names matching PATTERN, but if any of those resources have child resources, their deletion will fail unless the `--force` (`-f`) flag is also specified. 