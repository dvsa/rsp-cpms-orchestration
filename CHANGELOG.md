# Changelog

## [4.2.1](https://github.com/dvsa/rsp-cpms-orchestration/compare/v4.2.0...v4.2.1) (2026-12-08)


### Bug Fixes

* add pr title check to ensure release please pr are opened ([#116](https://github.com/dvsa/rsp-cpms-orchestration/issues/116)) ([32f5e04](https://github.com/dvsa/rsp-cpms-orchestration/commit/32f5e047f4da9941a135001939429465ce9cd4aa))

## [4.2.0](https://github.com/dvsa/rsp-cpms-orchestration/compare/v4.1.0...v4.2.0) (2026-12-07)


### Features

* upgrade to node 24 use osls instead of serverless and upgrade to aws sdk3 upgrade ([#113](https://github.com/dvsa/rsp-cpms-orchestration/issues/113)) ([2a8ab1c](https://github.com/dvsa/rsp-cpms-orchestration/commit/2a8ab1c79610726de12e930bacf440486f0e33ce))

## [4.1.0](https://github.com/dvsa/rsp-cpms-orchestration/compare/v4.0.0...v4.1.0) (2024-08-29)


### Features

* Add CPMS header for all CPMS requests ([#108](https://github.com/dvsa/rsp-cpms-orchestration/issues/108)) ([7c6d1ee](https://github.com/dvsa/rsp-cpms-orchestration/commit/7c6d1ee2ee4e7f0798ba8f890af1301e6d4663e2))


### Bug Fixes

* amending the workflow ([#110](https://github.com/dvsa/rsp-cpms-orchestration/issues/110)) ([b5836b2](https://github.com/dvsa/rsp-cpms-orchestration/commit/b5836b23d3f41c71807b936eae5365e5a9a09fe1))

## [4.0.0](https://github.com/dvsa/rsp-cpms-orchestration/compare/v3.1.2...v4.0.0) (2024-08-16)


### ⚠ BREAKING CHANGES

* Node 20 Compat and CI Bumps ([#102](https://github.com/dvsa/rsp-cpms-orchestration/issues/102))

### Features

* added identifying header cpms calls ([#105](https://github.com/dvsa/rsp-cpms-orchestration/issues/105)) ([6a8a06f](https://github.com/dvsa/rsp-cpms-orchestration/commit/6a8a06ffadc37969f6145cd10e0da86c3675013c))
* Node 20 Compat and CI Bumps ([#102](https://github.com/dvsa/rsp-cpms-orchestration/issues/102)) ([2a1f425](https://github.com/dvsa/rsp-cpms-orchestration/commit/2a1f425d269682f42c9281f5fa29b811126e8aef))

## [3.1.2](https://github.com/dvsa/rsp-cpms-orchestration/compare/v3.1.1...v3.1.2) (2023-03-08)


### Bug Fixes

* corrected logging issue when downloading reports ([#95](https://github.com/dvsa/rsp-cpms-orchestration/issues/95)) ([185bf2a](https://github.com/dvsa/rsp-cpms-orchestration/commit/185bf2a343878419188bef4564945d1c6a0dcd19))
* removed logging of reportObj in downloadReport, replaced with just report_ref ([185bf2a](https://github.com/dvsa/rsp-cpms-orchestration/commit/185bf2a343878419188bef4564945d1c6a0dcd19))

## [3.1.1](https://github.com/dvsa/rsp-cpms-orchestration/compare/v3.1.0...v3.1.1) (2023-03-01)


### Bug Fixes

* bump validation package ([#93](https://github.com/dvsa/rsp-cpms-orchestration/issues/93)) ([74f91f7](https://github.com/dvsa/rsp-cpms-orchestration/commit/74f91f70a6358ade656886e67cdd53c705adf31d))

## [3.1.0](https://github.com/dvsa/rsp-cpms-orchestration/compare/v3.0.0...v3.1.0) (2023-02-22)


### Features

* Add error handling for validation errors ([#87](https://github.com/dvsa/rsp-cpms-orchestration/issues/87)) ([c98db35](https://github.com/dvsa/rsp-cpms-orchestration/commit/c98db3555b0acbfcf22d1d2514a01ce402b273f5))


### Bug Fixes

* The S3 bucket path for the release webhook.  ([#91](https://github.com/dvsa/rsp-cpms-orchestration/issues/91)) ([2e4bf09](https://github.com/dvsa/rsp-cpms-orchestration/commit/2e4bf09b5b80fe50a5535ed07edaec010eb2771b))
