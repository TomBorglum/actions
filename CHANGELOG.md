# Changelog

## [3.5.1](https://github.com/TomBorglum/actions/compare/v3.5.0...v3.5.1) (2026-12-14)


### Dependencies

* Bump the published-actions group across 1 directory with 2 updates ([#36](https://github.com/TomBorglum/actions/issues/36)) ([ee2c137](https://github.com/TomBorglum/actions/commit/ee2c137498b57bd83cbc3d66293c8adf5973c37d))

## [3.5.0](https://github.com/TomBorglum/actions/compare/v3.4.0...v3.5.0) (2026-11-24)


### Features

* **direnv/setup:** rotate the cache-paths key on a manifest hash ([#32](https://github.com/TomBorglum/actions/issues/32)) ([cfbe0a2](https://github.com/TomBorglum/actions/commit/cfbe0a2e82e91c6d168928f5c0fee059f1ac6b9a))


### Dependencies

* Bump SonarSource/sonarqube-scan-action from 8.4.1 to 8.5.0 in /sonar/scan in the published-actions group across 1 directory ([#30](https://github.com/TomBorglum/actions/issues/30)) ([d35c08f](https://github.com/TomBorglum/actions/commit/d35c08f0e2db156d13dea3f86ffeaf4eb9067102))

## [3.4.0](https://github.com/TomBorglum/actions/compare/v3.3.0...v3.4.0) (2026-11-17)


### Features

* **direnv/setup:** cache caller-supplied paths on a rotating key ([#28](https://github.com/TomBorglum/actions/issues/28)) ([5038810](https://github.com/TomBorglum/actions/commit/5038810a1cec11a114fc3a717f21196bc37e6250))

## [3.3.0](https://github.com/TomBorglum/actions/compare/v3.2.0...v3.3.0) (2026-11-14)


### Features

* take an optional java-version in sonar/scan ([#27](https://github.com/TomBorglum/actions/issues/27)) ([d79fbce](https://github.com/TomBorglum/actions/commit/d79fbce339abe2f989c0924b8d497086d9e3e744))


### Dependencies

* Bump the published-actions group across 1 directory with 2 updates ([#25](https://github.com/TomBorglum/actions/issues/25)) ([54fe40b](https://github.com/TomBorglum/actions/commit/54fe40b7a3627e0cbbdbc132a1c2d21b2565c742))

## [3.2.0](https://github.com/TomBorglum/actions/compare/v3.1.0...v3.2.0) (2026-11-05)


### Features

* add aws/assume-role action ([#22](https://github.com/TomBorglum/actions/issues/22)) ([8ae7326](https://github.com/TomBorglum/actions/commit/8ae73268521d5bc9f0d518bf111b4c2f4918488e))

## [3.1.0](https://github.com/TomBorglum/actions/compare/v3.0.0...v3.1.0) (2026-11-02)


### Features

* add sonar/scan action ([#19](https://github.com/TomBorglum/actions/issues/19)) ([a2e6fca](https://github.com/TomBorglum/actions/commit/a2e6fcad23d1bb14a3cf5c3f006fe9de0c08ca23))
* **sonar/scan:** ship a single-input interface ([#21](https://github.com/TomBorglum/actions/issues/21)) ([941d417](https://github.com/TomBorglum/actions/commit/941d4170555b2471aadd8aad41a900d573db858e))

## [3.0.0](https://github.com/TomBorglum/actions/compare/v2.1.0...v3.0.0) (2026-10-16)


### ⚠ BREAKING CHANGES

* every action moved. `setup-direnv` is now `direnv/setup`, `update-pixi-dependencies` is now `pixi/upgrade-dependencies`, and `direnv/update-pixi` is now `direnv/upgrade-pixi`. The old paths are gone, so a workflow pinned to one fails to resolve an action rather than running old code - update the path and the pin to `@v3` together. The toolchain cache key changed from `setup-direnv-toolchains-` to `direnv-setup-toolchains-`, so the first run after upgrading repopulates the cache.

### Features

* add direnv/update-pixi action ([#12](https://github.com/TomBorglum/actions/issues/12)) ([8e3b31e](https://github.com/TomBorglum/actions/commit/8e3b31e8d2a5f90efcdf808e9fa966708e2b6b81))
* group every action under its domain and name the pixi actions upgrade ([#14](https://github.com/TomBorglum/actions/issues/14)) ([4163a99](https://github.com/TomBorglum/actions/commit/4163a99288f94d64e604d2ab3e7e3d997eeddda1))

## [2.1.0](https://github.com/TomBorglum/actions/compare/v2.0.0...v2.1.0) (2026-10-15)


### Features

* add update-pixi-dependencies action ([#8](https://github.com/TomBorglum/actions/issues/8)) ([bfcea93](https://github.com/TomBorglum/actions/commit/bfcea939f4d228cabc47ae16509ea865d2ddf03f))

## [2.0.0](https://github.com/TomBorglum/actions/compare/v1.0.0...v2.0.0) (2026-10-14)


### ⚠ BREAKING CHANGES

* `use pixi` now requires a pinned version as its first argument, so the template moves to second: `use pixi 0.81.0 python`. An .envrc using the old unversioned form fails the action. A workspace whose committed pixi.lock has drifted from its pixi.toml now also fails, where previously the lockfile was rewritten in place.

### Features

* require a pinned pixi version in the use pixi directive ([#5](https://github.com/TomBorglum/actions/issues/5)) ([0a7265a](https://github.com/TomBorglum/actions/commit/0a7265adbbf1f51082acc9b098338d6fd590a91c))


### Dependencies

* bump direnv to v2.38.2 ([#4](https://github.com/TomBorglum/actions/issues/4)) ([acef68e](https://github.com/TomBorglum/actions/commit/acef68e447d98b6d760a2e9e113a54eb068c62ac))

## 1.0.0 (2026-10-09)


### Features

* add setup-direnv action ([#2](https://github.com/TomBorglum/actions/issues/2)) ([1b84d19](https://github.com/TomBorglum/actions/commit/1b84d197319b7012a8684d29b23906a6cc3741bf))
