> draft, store spec version 1

A store is a folder that contains installed packages and information about relationships between them.

These store spec tries to satisfy the following requirements:

1. the store has to be human-friendly, when possible
2. the store structure should guarantee that two different packages cannot have the same path.
3. the destination path of a package should be known after the resolve step (before fetch).

## Store location

### Global store

A global store should be located at `~/.store/<version>` by default.

### Dedicated store

A dedicated store should be at `node_modules/.store`.

## Store directory structure

Path structure: `<package source>/<package id>`. The path to a package in the store is the package's ID.

### Packages from npm registry

`<registry URL>/<package name>/<package version>`

E.g.:

```
registry.npmjs.org/gulp/2.1.0
registry.npmjs.org/@cycle/dom/14.1.0
```

### Packages from git

`<git URL domain>/<git path>/<commit hash>`

E.g.: `github.com/alexGugel/ied/b246270b53e43f1dc469df0c9b9ce19bb881e932`

### Tarballs

`<domain>/<path to tarball>`

E.g.: `registry.npmjs.org/is-array/-/is-array-1.0.1`

### Local dependencies

Local dependencies are just linked, not copy-pasted as with npm.

## `store.yaml`

A file that contains the store graph. All keys should be sorted.

### `storeSpecVersion`

Specifies with which store spec is the store compatible.

### `packages[packageId].dependents`

A dictionary that shows what packages are dependent on each of the package from the store. The dependent packages can be other packages from the store, or packages that use the store to install their dependencies.

For example, `pnpm` has a dependency on `npm` and `semver`. But `semver` is also a dependency of `npm`. It means that after installation, the `store.yaml` would have connections like this in the `dependents` property:

```yaml
packages:
  registry.npmjs.org/semver/5.3.0: 
    dependents:
      - /home/john_smith/src/pnpm
      - registry.npmjs.org/npm/3.10.2
  registry.npmjs.org/npm@3.10.2:
    dependents:
      - /home/john_smith/src/pnpm
```

### `packages[packageId].dependencies`

A dictionary that is the opposite of `dependents`. However, it contains not just a list of dependency names but a map of the dependencies to their exact resolved ID.

```yaml
packages:
  /home/john_smith/src/pnpm:
    dependencies:
      npm: registry.npmjs.org/npm/3.10.2
      semver: registry.npmjs.org/semver/5.3.0
  registry.npmjs.org/npm@3.10.2:
    dependencies:
      semver: registry.npmjs.org/semver/5.3.0
```

## `.modules.yaml`

In order to disallow the usage of different stores from the same node_modules, the `.modules.yaml` file contains information about the origin of packages. This file is required only in node_modules that are outside of the store and has to be in the root of the node_modules folder.

### `storePath`

Has the absolute path to the store that is used for installing the dependencies.

### `packageManager`

Has the name of the package manager that was used for installing the dependencies.