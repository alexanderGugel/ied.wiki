# Package store spec

A store is a folder that contains installed packages and information about relationships between them.

These store spec tries to satisfy the following requirements:

1. the store has to be human-friendly, when possible
2. the store structure should guarantee that two different packages cannot have the same path.
3. the destination path of a package should be known after the resolve step (before fetch).

## Store directory structure

Path structure: `<package source>/<package id>`

### Packages from npm registry

`<registry URL>/<package name>/<package version>`

E.g.: `registry.npmjs.org/gulp/2.1.0`

### Packages from git

`<git URL domain>/<git path>/<commit hash>`

E.g.: `github.com/alexGugel/ied/b246270b53e43f1dc469df0c9b9ce19bb881e932`

### Tarballs

`<domain>/<path to tarball>`

E.g.: `registry.npmjs.org/is-array/-/is-array-1.0.1`