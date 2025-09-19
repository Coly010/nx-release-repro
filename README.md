# Reproduction of Nx Release Issue when Package contains Dependency on npm package that exists in source in workspace

## packages and relationships
`foo` - base package
`bar` - package that depends on `foo` - uses version from npm
`baz` - package that depends on `foo` - uses workspace:* to use linked workspace version

## Issue

When running `nx release`, `bar` tries to update `@acme/foo` to the version that is being newly released.
As bar depends on an older version of `@acme/foo` it should not be updated.

The problem comes from the graph.

The graph is not interpreting the dependency on `@acme/foo` as an `npm:` dependency and rather a dependency on the source package in the workspace.