## [1.1.5](https://github.com/zextras/carbonio-storages-ce/compare/v1.1.4...v1.1.5) (2026-12-21)

### Bug Fixes

* [CO-5081] create log and store dirs from the systemd unit ([62c4655](https://github.com/zextras/carbonio-storages-ce/commit/62c4655c0ca7601a22ced5bc66788297544088bc))
* [CO-5081] install systemd units with mode 0644 ([8bf9de0](https://github.com/zextras/carbonio-storages-ce/commit/8bf9de06377f5613dbeb84583abc42dba09f464f))

## [1.1.4](https://github.com/zextras/carbonio-storages-ce/compare/v1.1.3...v1.1.4) (2026-12-17)

### Bug Fixes

* [CO-4999] point the pkg cache to a writable dir ([4572477](https://github.com/zextras/carbonio-storages-ce/commit/45724777f96d9c0d4e5e5924fdfd09a9d8dee6dd))

## [1.1.3](https://github.com/zextras/carbonio-storages-ce/compare/v1.1.2...v1.1.3) (2026-11-17)

### Bug Fixes

* [CO-3502] bind the storages sidecar to carbonio-storages lifecycle ([#324](https://github.com/zextras/carbonio-storages-ce/issues/324)) ([07d91d7](https://github.com/zextras/carbonio-storages-ce/commit/07d91d73d25569d99da1c01b22ddaaaf47b084c9))

## [1.1.2](https://github.com/zextras/carbonio-storages-ce/compare/v1.1.1...v1.1.2) (2026-11-16)

### Bug Fixes

* **docker:** create sidecar system users - CO-3612 ([#321](https://github.com/zextras/carbonio-storages-ce/issues/321)) ([a460085](https://github.com/zextras/carbonio-storages-ce/commit/a460085dc6dc2caba2d4ae2013b954386cc6dc10))
* **filestore:** write blobs atomically and handle write errors ([#322](https://github.com/zextras/carbonio-storages-ce/issues/322)) ([7207008](https://github.com/zextras/carbonio-storages-ce/commit/7207008d5dea9825500fe8a379b5639986f52512))

## [1.1.1](https://github.com/zextras/carbonio-storages-ce/compare/v1.1.0...v1.1.1) (2026-11-03)

### Bug Fixes

* **setup:** reuse a deterministic Consul token per node - CO-3612 ([#312](https://github.com/zextras/carbonio-storages-ce/issues/312)) ([a6cef31](https://github.com/zextras/carbonio-storages-ce/commit/a6cef316f3a1832f23f1bb05d2e77baf81d27abc))

## [1.1.0](https://github.com/zextras/carbonio-storages-ce/compare/1.0.17...1.1.0) (2026-09-17)

### Features

* **ci:** [IN-951] add arm64 platform to docker image builds ([#252](https://github.com/zextras/carbonio-storages-ce/issues/252)) ([bf0e1fe](https://github.com/zextras/carbonio-storages-ce/commit/bf0e1fe3f64a3a6911c7fd4ad54b664b1843975e))
* **packaging:** use arch=('any') for architecture-independent package ([#248](https://github.com/zextras/carbonio-storages-ce/issues/248)) ([cb8b183](https://github.com/zextras/carbonio-storages-ce/commit/cb8b183174b2881f65afb8f5cb4a8eb65f53428d))

### Bug Fixes

* **ci:** cap vitest forks to 2 to prevent k8s CPU saturation ([d8b9b22](https://github.com/zextras/carbonio-storages-ce/commit/d8b9b22b3b30b660de4c4a51653a6bb6b31a33a3))
* **release:** run semanticRelease() inside nodejs-22 container ([2413654](https://github.com/zextras/carbonio-storages-ce/commit/2413654b2ead93dc06a7a724bc75101f56829c3f))
* **release:** tagFormat must match current unprefixed tag scheme ([8e8b03a](https://github.com/zextras/carbonio-storages-ce/commit/8e8b03aa8e4761770b126f4a25689a5edec47dfa))
* resolve Dockerfile build failure from pnpm audit vulnerabilities ([27a4900](https://github.com/zextras/carbonio-storages-ce/commit/27a490073e4c26186b1943d5a6cc142c39880108))

### Reverts

* Revert "fix(release): run semanticRelease() inside nodejs-22 container" ([43b3450](https://github.com/zextras/carbonio-storages-ce/commit/43b34500b742f904991569c626a6e601159ccea2)), closes [#2](https://github.com/zextras/carbonio-storages-ce/issues/2) [#3](https://github.com/zextras/carbonio-storages-ce/issues/3)
