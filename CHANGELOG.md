# Changelog

## 1.2.1 (2026-12-24)

## What's Changed
* fix(deps): update openapitools/openapi-generator-cli docker tag to v7.16.0 by @devopsarr[bot] in https://github.com/devopsarr/readarr-py/pull/54
* fix(deps): update openapitools/openapi-generator-cli docker tag to v7.18.0 by @devopsarr[bot] in https://github.com/devopsarr/readarr-py/pull/57
* fix(deps): update openapitools/openapi-generator-cli docker tag to v7.19.0 by @devopsarr[bot] in https://github.com/devopsarr/readarr-py/pull/58
* fix(deps): update openapitools/openapi-generator-cli docker tag to v7.20.0 by @devopsarr[bot] in https://github.com/devopsarr/readarr-py/pull/59
* chore: add files for relase please v4 migration by @devopsarr[bot] in https://github.com/devopsarr/readarr-py/pull/60
* fix(deps): update openapitools/openapi-generator-cli docker tag to v7.21.0 by @devopsarr[bot] in https://github.com/devopsarr/readarr-py/pull/61
* fix(deps): update openapitools/openapi-generator-cli docker tag to v7.22.0 by @devopsarr[bot] in https://github.com/devopsarr/readarr-py/pull/62
* fix(deps): update openapitools/openapi-generator-cli docker tag to v7.23.0 by @devopsarr[bot] in https://github.com/devopsarr/readarr-py/pull/63
* fix(deps): update openapitools/openapi-generator-cli docker tag to v7.24.0 by @devopsarr[bot] in https://github.com/devopsarr/readarr-py/pull/64
* fix(deps): update openapitools/openapi-generator-cli docker tag to v7.25.0 by @devopsarr[bot] in https://github.com/devopsarr/readarr-py/pull/65
* fix(deps): update openapitools/openapi-generator-cli docker tag to v7.26.0 by @devopsarr[bot] in https://github.com/devopsarr/readarr-py/pull/66
* fix(deps): update openapitools/openapi-generator-cli docker tag to v7.27.0 by @devopsarr[bot] in https://github.com/devopsarr/readarr-py/pull/67
* chore: edit changelog type to github by @devopsarr[bot] in https://github.com/devopsarr/readarr-py/pull/68
* fix(deps): update openapitools/openapi-generator-cli docker tag to v7.28.0 by @devopsarr[bot] in https://github.com/devopsarr/readarr-py/pull/69
* fix(deps): update openapitools/openapi-generator-cli docker tag to v7.29.0 by @devopsarr[bot] in https://github.com/devopsarr/readarr-py/pull/70


**Full Changelog**: https://github.com/devopsarr/readarr-py/compare/v1.2.0...v1.2.1

## [1.2.0](https://github.com/devopsarr/readarr-py/compare/v1.1.0...v1.2.0) (2025-09-02)


### Features

* update readarr build job to v0.4.10.2734 ([7287bd5](https://github.com/devopsarr/readarr-py/commit/7287bd54c219fe6f3ac1aa158ad732a19358271a))


### Bug Fixes

* **deps:** update openapitools/openapi-generator-cli docker tag to v7.12.0 ([8fecba5](https://github.com/devopsarr/readarr-py/commit/8fecba557e98a235848377f1c14fcbe084c4006c))
* **deps:** update openapitools/openapi-generator-cli docker tag to v7.15.0 ([f62f707](https://github.com/devopsarr/readarr-py/commit/f62f7075fdc3ea82d6bfbb1fb8cbaccd43033774))

## [1.1.0](https://github.com/devopsarr/readarr-py/compare/v1.0.1...v1.1.0) (2025-01-20)


### Features

* remove broken root api path ([6d8cb78](https://github.com/devopsarr/readarr-py/commit/6d8cb7840172137d99be224cb026bbe62bf19e39))


### Bug Fixes

* **deps:** update openapitools/openapi-generator-cli docker tag to v7.10.0 ([424fd63](https://github.com/devopsarr/readarr-py/commit/424fd63b7359269a1bbd8ad205ff7bfc6e09985a))
* **deps:** update openapitools/openapi-generator-cli docker tag to v7.11.0 ([a76f801](https://github.com/devopsarr/readarr-py/commit/a76f801431f120a637afdcf73d216060c3148fd0))
* **deps:** update openapitools/openapi-generator-cli docker tag to v7.9.0 ([3f46f50](https://github.com/devopsarr/readarr-py/commit/3f46f50634f7456dba2ec596d599f4153200bed5))

## [1.0.1](https://github.com/devopsarr/readarr-py/compare/v1.0.0...v1.0.1) (2024-02-21)


### Bug Fixes

* map Field to ContractField to avoid pydantic issue ([6023edc](https://github.com/devopsarr/readarr-py/commit/6023edc3b8a96d27602c1898f881d6353b61b030))

## [1.0.0](https://github.com/devopsarr/readarr-py/compare/v1.0.0...v1.0.0) (2024-02-20)


### ⚠ BREAKING CHANGES

* **devopsarr/prowlarr-py#39:** update sdk generator to use pydantic 2.x

### Features

* **devopsarr/prowlarr-py#11:** add request timeout to config ([04646e9](https://github.com/devopsarr/readarr-py/commit/04646e992e0cd9d6444170c9e27d5f42331b3d0f))
* **devopsarr/prowlarr-py#39:** update sdk generator to use pydantic 2.x ([c843093](https://github.com/devopsarr/readarr-py/commit/c84309355d97898483a95480397a683a2d1dc7be))
* first configuration ([47980ec](https://github.com/devopsarr/readarr-py/commit/47980ecac9a2475e556658cd52f8eac427c77152))
* inject api version into readme ([04617a6](https://github.com/devopsarr/readarr-py/commit/04617a6f95db165cde2c5019297eddcd7386ca9e))
* pin openapi version and add version management ([c8aff3c](https://github.com/devopsarr/readarr-py/commit/c8aff3c0460da060712f0c22ad188c60895e1087))
* sdk generation alignment ([ada5e4d](https://github.com/devopsarr/readarr-py/commit/ada5e4d73e85148165f12bd2c638288e621981d9))
* update readarr swagger location ([c65593f](https://github.com/devopsarr/readarr-py/commit/c65593fcdb5e1e2452ea03962648869d9c32c67f))


### Bug Fixes

* **devopsarr/radarr-py#6:** indentation error on config ([c496628](https://github.com/devopsarr/readarr-py/commit/c496628211bed151a8ee8a3f857d7b7ec0d9f027))
* **devopsarr/sonarr-py#6:** remove timespan validator ([d3eae94](https://github.com/devopsarr/readarr-py/commit/d3eae9406fc9452ab92a8db5c1a357c07a308673))
* **python:** wrong release versioning on configuration.py ([9d9aa25](https://github.com/devopsarr/readarr-py/commit/9d9aa25049832d8564afcaaae16e9c62483dba8a))
* release please commented lines ([c0c050d](https://github.com/devopsarr/readarr-py/commit/c0c050def934208468f9d8c927d2df281f941d5c))
* remove middle elements from method name ([88bee52](https://github.com/devopsarr/readarr-py/commit/88bee52cd5274d42e08d3d98c6e7f85430eca446))
* set pydantic version ([c329136](https://github.com/devopsarr/readarr-py/commit/c3291365828914dbcb31fa0771acb25430b18b92))


### Miscellaneous Chores

* release 1.0.0 ([1441393](https://github.com/devopsarr/readarr-py/commit/14413933ac0d8b3e4ef104cd0053e02867d7e279))

## [1.0.0](https://github.com/devopsarr/readarr-py/compare/v0.4.1...v1.0.0) (2024-02-15)


### ⚠ BREAKING CHANGES

* **devopsarr/prowlarr-py#39:** update sdk generator to use pydantic 2.x

### Features

* **devopsarr/prowlarr-py#39:** update sdk generator to use pydantic 2.x ([c843093](https://github.com/devopsarr/readarr-py/commit/c84309355d97898483a95480397a683a2d1dc7be))
* inject api version into readme ([04617a6](https://github.com/devopsarr/readarr-py/commit/04617a6f95db165cde2c5019297eddcd7386ca9e))


### Bug Fixes

* **python:** wrong release versioning on configuration.py ([9d9aa25](https://github.com/devopsarr/readarr-py/commit/9d9aa25049832d8564afcaaae16e9c62483dba8a))
* release please commented lines ([c0c050d](https://github.com/devopsarr/readarr-py/commit/c0c050def934208468f9d8c927d2df281f941d5c))
* remove middle elements from method name ([88bee52](https://github.com/devopsarr/readarr-py/commit/88bee52cd5274d42e08d3d98c6e7f85430eca446))

## [0.4.1](https://github.com/devopsarr/readarr-py/compare/v0.4.0...v0.4.1) (2023-07-21)


### Bug Fixes

* set pydantic version ([c329136](https://github.com/devopsarr/readarr-py/commit/c3291365828914dbcb31fa0771acb25430b18b92))

## [0.4.0](https://github.com/devopsarr/readarr-py/compare/v0.3.0...v0.4.0) (2023-07-17)


### Features

* update readarr swagger location ([c65593f](https://github.com/devopsarr/readarr-py/commit/c65593fcdb5e1e2452ea03962648869d9c32c67f))

## [0.3.0](https://github.com/devopsarr/readarr-py/compare/v0.2.2...v0.3.0) (2023-05-17)


### Features

* **devopsarr/prowlarr-py#11:** add request timeout to config ([04646e9](https://github.com/devopsarr/readarr-py/commit/04646e992e0cd9d6444170c9e27d5f42331b3d0f))
* pin openapi version and add version management ([c8aff3c](https://github.com/devopsarr/readarr-py/commit/c8aff3c0460da060712f0c22ad188c60895e1087))

## [0.2.2](https://github.com/devopsarr/readarr-py/compare/v0.2.1...v0.2.2) (2023-03-27)


### Bug Fixes

* **devopsarr/sonarr-py#6:** remove timespan validator ([d3eae94](https://github.com/devopsarr/readarr-py/commit/d3eae9406fc9452ab92a8db5c1a357c07a308673))

## [0.2.1](https://github.com/devopsarr/readarr-py/compare/v0.2.0...v0.2.1) (2023-03-24)


### Bug Fixes

* **devopsarr/radarr-py#6:** indentation error on config ([c496628](https://github.com/devopsarr/readarr-py/commit/c496628211bed151a8ee8a3f857d7b7ec0d9f027))

## [0.2.0](https://github.com/devopsarr/readarr-py/compare/v0.1.0...v0.2.0) (2023-03-24)


### Features

* sdk generation alignment ([ada5e4d](https://github.com/devopsarr/readarr-py/commit/ada5e4d73e85148165f12bd2c638288e621981d9))

## 0.1.0 (2023-01-24)


### Features

* first configuration ([47980ec](https://github.com/devopsarr/readarr-py/commit/47980ecac9a2475e556658cd52f8eac427c77152))
