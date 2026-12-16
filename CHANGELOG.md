# Changes

## [0.2.0](https://github.com/prantlf/node-vpman/compare/v0.1.2...v0.2.0) (2026-12-16)

### Chores

* Upgrade dependencies ([c4369fe](https://github.com/prantlf/node-vpman/commit/c4369fe446f1b195a2d433a3fddae730984cd794))
* Switch from vp to go-vp ([2f36de2](https://github.com/prantlf/node-vpman/commit/2f36de22f72444ecbf9141489b29a59890d89ec7))

### BREAKING CHANGES

Switching from vp to go-vp shouldn't break most
integrations. The tools are "almost" interchangeable. But there're
subtle differences in parameters:
* Bumping the product version is enabled by default. The argument
  changed from enabliong to disabling:
  - -u|--bump-product to -U|--no-bump-product

node-newchanges is installed as a peer dependency now.
It shouldn't break anything, because nodechanges is called as a binary
in PATH. But it's a dependency installation change, which different
package managers may handle differently.

## [0.1.2](https://github.com/prantlf/node-vpman/compare/v0.1.1...v0.1.2) (2024-04-01)

### Bug Fixes

* Upgrade dependencies to rename cache directory ([72dbb01](https://github.com/prantlf/node-vpman/commit/72dbb01546318378f8ca7870a205e2f7b7921be7))

## [0.1.1](https://github.com/prantlf/node-vpman/compare/v0.1.0...v0.1.1) (2024-03-31)

### Bug Fixes

* Upgrade dependencies to use download cache ([d2fe627](https://github.com/prantlf/node-vpman/commit/d2fe627ba43d084f9bfb116ce4346f464b7f5b9b))

## [0.1.0](https://github.com/prantlf/node-vpman/compare/v0.0.1...v0.1.0) (2024-03-29)

### Features

* Initial release ([84d6f1d](https://github.com/prantlf/node-vpman/commit/84d6f1d539a871ea4c93f45ef2488ec11e3f4e55))

## 0.0.1 (2024-03-29)

Initial release
