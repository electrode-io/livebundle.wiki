## Release Instructions

The release process is in two steps.

1. Run `yarn lerna version` from your workstation. This will version / tag any LiveBundle package that have changed since last release. Changes are either direct changes to package, or transitive changes in case a dependent package has changed. Choose the right versions for each updated package when prompted _(most of the time it will be just patch changes)_.

2. Once first step is completed successfully, trigger the [Release to NPM](https://github.com/electrode-io/livebundle/actions/workflows/release.yml) GitHub Action Workflow for `master` branch.

Please make sure to write release notes for each of the new package versions. 
