### 1st Set: Conformance and Tests
 * Update the vendor tool to use the latest vendor spec:
  - change upper case to lower
  - change vendor to canonical
  - preserve unknown fields ([un]marshal to map[string]interface{})
 * Add tests:
  - Setup artificial GOPATH
  - dynamically write new package tree in new GOPATH
  - vendor files
  - verify for correctness
 * Currently the tool expects all vendor files to be found in "internal/vendor.json". This restriction has been lifted. When searching for external vendor files only look for "vendor.json".

### 2nd Set: Performance and Reuse
 * Refactor how the internals work. (depends on adding tests)
 * Update the rewrite package api to setup multiple operations before actually performing them.
 * Document rewrite package api (after update).
 * Resolve Issue #9 (how to handle _test.go files)

### 3rd Set: Design and Features
 * Add ability to work with remote repositories (design TBD).
 * Right now the vendor tool only vendors packages into a local project. What would a design look like that would vendor into other namespaces?
 * Consider other features
  - "vendor backport" issue #7
  - tree shaking on copy
  - write down in the vendor file where the package came from (URL, file path) if different then the canonical field.
 * Revisit where to store rewritten packages.
