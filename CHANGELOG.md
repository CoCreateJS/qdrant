## [3.0.2](https://github.com/CoCreateJS/qdrant/compare/v3.0.1...v3.0.2) (2026-12-10)


### Bug Fixes

* update CoCreate dependency ranges ([93eb18d](https://github.com/CoCreateJS/qdrant/commit/93eb18dceaafae50bcff31eb6f01351657fff409))

## [3.0.1](https://github.com/CoCreateJS/qdrant/compare/v3.0.0...v3.0.1) (2026-12-10)


### Bug Fixes

* update dependencies and release automation ([fd75ffe](https://github.com/CoCreateJS/qdrant/commit/fd75ffea2e6d2a9bb014c6350bc82ca8af07b804))

# [3.0.0](https://github.com/CoCreateJS/qdrant/compare/v2.0.2...v3.0.0) (2026-12-04)


* feat!: use camelCase identity fields ([8bba731](https://github.com/CoCreateJS/qdrant/commit/8bba731bcf56702b503dd70586477f3469c8ef07))


### Bug Fixes

* standardize execute database payloads ([69a78a6](https://github.com/CoCreateJS/qdrant/commit/69a78a6008731f2a1be1fd91f48bb5b29f0a3b5c))
* update server dependencies and database behavior ([e816570](https://github.com/CoCreateJS/qdrant/commit/e816570360dfeecb24e0eb10cc9e8ad4e694b710))


### BREAKING CHANGES

* Replace organization_id and user_id contracts with organizationId and userId.

## [2.0.2](https://github.com/CoCreateJS/qdrant/compare/v2.0.1...v2.0.2) (2026-11-07)


### Bug Fixes

* bump CoCreate dependency versions ([baad0d9](https://github.com/CoCreateJS/qdrant/commit/baad0d92d964107df3ae8887e88cdb4d4f79c6f0))

## [2.0.1](https://github.com/CoCreateJS/qdrant/compare/v2.0.0...v2.0.1) (2026-11-05)


### Bug Fixes

* upgrade CoCreate dependencies to v2 ([a03f9b2](https://github.com/CoCreateJS/qdrant/commit/a03f9b2e6c3a9f86232de1088308129b3197e0f8))

# [2.0.0](https://github.com/CoCreateJS/qdrant/compare/v1.1.1...v2.0.0) (2026-11-02)


### Bug Fixes

* add Deno specific entries to .gitignore ([1a62aa0](https://github.com/CoCreateJS/qdrant/commit/1a62aa088946fa4691ea685347b831f8f0c7edd0))
* bump [@cocreate](https://github.com/cocreate) dependencies ([73e5f25](https://github.com/CoCreateJS/qdrant/commit/73e5f2554ccf681ecc2cb0562f360381dbcf7b5f))
* bump versions ([97b0cb0](https://github.com/CoCreateJS/qdrant/commit/97b0cb0a50cfbb33a1ee9397a95a57f1cee8da5e))
* bump versions ([0658270](https://github.com/CoCreateJS/qdrant/commit/06582704d540fe6d2da2c57678924c09ed9229cf))
* bumped dependencies ([90fd975](https://github.com/CoCreateJS/qdrant/commit/90fd975a673510fb551e41ed04993ffcd4636835))
* remove trailing slash from node_modules entry in .gitignore ([46f078b](https://github.com/CoCreateJS/qdrant/commit/46f078b3e509477b72b13db3bbbd30d9fa8c6aa7))
* remove unused error handling and worker thread logic from index.js ([b1e3b57](https://github.com/CoCreateJS/qdrant/commit/b1e3b57fb917e2ac95616a2f242007034a58632f))
* replace legacy $filter field with filter ([91f87c7](https://github.com/CoCreateJS/qdrant/commit/91f87c7c881249d6bfd758b7a886e2b1b2d5a8f7))
* update exports path for dist in package.json ([5522d02](https://github.com/CoCreateJS/qdrant/commit/5522d02a835fda6f3d2de3d3ae88f9f33fdee420))
* update git url ([0b3b9d4](https://github.com/CoCreateJS/qdrant/commit/0b3b9d48cd12961764c6bc0c1e0ce30912ea4354))
* update GitHub Actions to use latest versions and sync package.json description ([3b0b6cd](https://github.com/CoCreateJS/qdrant/commit/3b0b6cd9cdf332888ffba78cbdd25720d3a974ad))


### chore

* record package identity migration as breaking ([0c613fa](https://github.com/CoCreateJS/qdrant/commit/0c613faa7c77155a7100f6f6eb7a7ad211134a34))


### Features

* add object operations for Qdrant collection management ([a7f0265](https://github.com/CoCreateJS/qdrant/commit/a7f02651c33d9c5b3197d6dc891858c81534c9b3))
* aded dist ([11209a2](https://github.com/CoCreateJS/qdrant/commit/11209a21e46be1d53fb2c2cd03881ae4cf61fda5))
* bump all dependencies ([704077d](https://github.com/CoCreateJS/qdrant/commit/704077d06513513ec83713ac72db9a7b67c8152a))
* bumped all dependency versions ([afbcaa3](https://github.com/CoCreateJS/qdrant/commit/afbcaa3735376002555308a7ed588b10a5e3e640))
* dist build ([f823ab2](https://github.com/CoCreateJS/qdrant/commit/f823ab2a3cd0ae90da4feee89f2580201076b8a7))
* enhance package exports and add self-cleaning bundle plugin ([35a575d](https://github.com/CoCreateJS/qdrant/commit/35a575d1debbaaa6e90352c1a46e1e1d555da7ec))
* implement Qdrant worker isolate with error handling and add webpack configuration ([d7df3ad](https://github.com/CoCreateJS/qdrant/commit/d7df3ad4abf811e50329948be0f9400bf8e78159))
* integrate SelfCleaningBundlePlugin into webpack configuration and remove installer config ([03e1c31](https://github.com/CoCreateJS/qdrant/commit/03e1c310a15ada3593ed431a691fb08cb44edb77))


### BREAKING CHANGES

* Consumers must install packages from the @cocreate scope and use CoCreateJS repository identities; previous package and repository identities are no longer supported.

## [1.1.1](https://github.com/CoCreateJS/CoCreate-qdrant/compare/v1.1.0...v1.1.1) (2026-07-19)


### Bug Fixes

* set default branch to main ([dd18ba1](https://github.com/CoCreateJS/CoCreate-qdrant/commit/dd18ba1388e886cc78d50a4c1ea2b04a51e10881))

# [1.1.0](https://github.com/CoCreateJS/CoCreate-qdrant/compare/v1.0.0...v1.1.0) (2026-07-19)


### Features

* Update LICENSE to clarify commercial use terms ([043b1f3](https://github.com/CoCreateJS/CoCreate-qdrant/commit/043b1f30b265ff4cf29eaa9325eb928f10dce188))
* Update README to reflect Qdrant integration and enhance documentation ([75a90f5](https://github.com/CoCreateJS/CoCreate-qdrant/commit/75a90f57235ca10e510d6ccd08711ca531582e28))

# 1.0.0 (2026-07-19)


### Features

* Initial Release ([680edcd](https://github.com/CoCreateJS/CoCreate-qdrant/commit/680edcdb395e42bf83ae186db28fc5ebb1cb326a))

# 1.0.0 (2026-07-18)


### Bug Fixes

* CHANGELOG.md ([c393138](https://github.com/CoCreateJS/CoCreate-qdrant/commit/c393138b27c75a4137ce75d30af675f7c2567607))


### Features

* Initial Release ([35ee66a](https://github.com/CoCreateJS/CoCreate-qdrant/commit/35ee66a079c60c40898e2456396dc9dbab000de0))
