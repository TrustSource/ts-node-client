# ts-node-client

## Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## 3.4.23 - 2026-12-31

### Security
* bump js-yaml to 4.3.3 (GHSA-2xrw-5p2q-h55j)
* override glob to 15.0.20 for dev tooling (GHSA-ph72-6qx5-m2gq, GHSA-w4g8-mp59-hhc3)
* refresh vulnerable transitive dev dependencies


## 3.4.22 - 2026-12-23

### Security
* bump axios to 1.22.0 (GHSA-6746-99mh-37fc, GHSA-26pv-57r2-4g6r)
* bump semver to 7.8.6 (GHSA-rfgr-cjwv-66j6)
* bump transitive semver 6.x to 6.3.2 for dev tooling (GHSA-rfgr-cjwv-66j6)


## 3.4.21 - 2026-12-08

### Security
* override cross-spawn to 7.1.2 for dev tooling (GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f)
* override glob to 14.0.8 for dev tooling (GHSA-qxr8-q827-836c, GHSA-c6wh-w8c3-cv3g)
* override minimatch to 11.0.11 for dev tooling (GHSA-3924-r96c-gp9w)
* raise matching Yarn resolutions for glob, minimatch and cross-spawn


## 3.4.20 - 2026-11-19

### Security
* add Yarn resolutions for glob 14.0.4 under mocha (GHSA-3g3m-2fjr-6pw4)
* add Yarn resolutions for minimatch 11.0.8 under mocha and eslint-plugin-sonarjs (GHSA-g3hv-75wg-m249)
* align serialize-javascript Yarn resolution with npm override (^7.1.3)


## 3.4.19 - 2026-11-11

### Security
* bump follow-redirects to 1.16.3 (GHSA-mrwp-f3q8-3g9p)
* override glob to 14.0.4 for dev tooling (GHSA-3g3m-2fjr-6pw4)
* override minimatch to 11.0.8 for dev tooling (GHSA-g3hv-75wg-m249)
* require serialize-javascript ^7.1.3 (GHSA-m5mm-p8h7-m29v)


## 3.4.18 - 2026-10-22

### Security
* bump follow-redirects to 1.16.1 (GHSA-q3jh-wrc6-jgq8, GHSA-8r9p-f939-6h3c)


## 3.4.17 - 2026-10-01

### Changed
* bump dependencies


## 3.4.16 - 2026-09-14

### Changed
* bump dependencies


## 3.4.15 - 2026-08-11

### Changed
* bump dependencies


## 3.4.14 - 2026-07-20

### Changed
* bump dependencies


## 3.4.13 - 2026-06-23

### Changed
* bump dependencies


## 3.4.12 - 2026-05-08

### Changed
* bump dependencies


## 3.4.11 - 2026-04-13

### Changed
* bump dependencies


## 3.4.10 - 2026-03-18

### Changed
* bump dependencies


## 3.4.9 - 2026-02-11

### Changed
* bump dependencies


## 3.4.8 - 2026-01-28

### Changed
* bump dependencies and SECURITY


## 3.4.7 - 2025-11-17

### Changed
* bump dependencies


## 3.4.6 - 2025-09-14

### Changed
* bump dependencies


## 3.4.5 - 2025-07-23

### Changed
* bump dependencies


## 3.4.4 - 2025-07-22

### Fixed
* 403 request error


## 3.4.3 - 2025-07-22

### Changed
* bump dependencies
* full url optional param
* changelog moved


## 3.4.2 - 2024-08-20

### Changed
* docs update


## 3.4.1 - 2024-08-13

### Changed
* update to cyclonedx version 1.6

### Fixed
* axios 1.7.2 allows SSRF via unexpected behavior where requests for path relative URLs get processed as protocol relative URLs.


## 3.4.0 - 2024-06-18

### Changed
* switch to API v2


## 3.3.3 - 2024-04-01

### Fixed
* package-lock.json parser will fix sub-dependencies names


## 3.3.2 - 2024-03-29

### Changed
* update GithubActions to node 20.x


## 3.3.1 - 2024-03-29

### Changed
* automate dependency scans


## 3.3.0 - 2024-03-27

### Changed
* migrated to packageurl-js@1.2.1
* Bump dependencies


## 3.2.5 - 2024-03-21

### Changed
* Bump dependencies


## 3.2.4 - 2024-01-17

### Changed
* Bump dependencies


## 3.2.3 - 2023-11-24

### Changed
* Bump `axios` to fix vulnerabilities

### Fixed
* Fallback missing versions to `0.0.0`


## 3.2.2 - 2023-09-06

### Added
* Automatically publish releases from main branch


## 3.2.1 - 2023-08-14

### Fixed
* --includeDevDependencies false now properly disables devDependencies


## 3.2.0 - 2023-08-01

### Added
* support package-lock.json v.3

### Changed
* bump dependencies


## 3.1.0 - 2023-04-20

### Added
* support for yarn v2+ lock files
  
### Changed
* project migrated to yarn 3.5


## 3.0.1 - 2023-02-08

### Changed
* docs updated


## 3.0.0 - 2023-02-08

### Changed
* `npm.ls` cli -> `package-lock.json` or `package.json` or `yarn.lock` parse
* npm removed
* updated dependencies


## 2.1.3 - 2022-12-26

### Changed
* Migrate versions of dependencies


## 2.0.*

### Changed
* Support new scan tool and fix problem with programmatic API for >= npm@8.0.0
* Stop usage of [`global-npm`](https://github.com/dracupid/global-npm) until we find new resolution
* Get back `npm` as local dependency


## 1.8.*

### Changed
* SBOM
* **--saveAs** and **--saveAsFormat**
* Bump minimist from 1.2.5 to 1.2.6
* Bump urijs from 1.19.10 to 1.19.11
* replace packageurl-js with simple local function
* improve docs


## 1.7.*

### Changed
* request -> axios
* fix dependencies
* doc fixes


## 1.6.*

### Changed
* **--breakOnWarnings** and **--breakOnViolations**
* Bump devDependencies


## 1.5.*

### Changed
* Describe `Error: The programmatic API was removed in npm v8.0.0`
* Bump devDependencies
* Introduce sonarjs


## 1.4.*

### Added
* option **--includeDevDependencies**. It is allow to scan dev dependencies

### Changed
* Bump glob-parent from 5.1.1 to 5.1.2
* Bump path-parse from 1.0.6 to 1.0.7
* Bump lodash from 4.17.19 to 4.17.21
* Bump y18n from 4.0.0 to 4.0.1


## 1.3.*

### Changed
* Use [`global-npm`](https://github.com/dracupid/global-npm) (meaning `npm` is no longer a dependency of `ts-node-client`)


## 1.2.*

### Added
* option **--brakeOnViolations**. It is fail build in case any violations after scan transferred.
* option **--brakeOnWarnings**. It is fail build in case any warning after scan transferred.


## 1.1.*

### Changed
* userName is not required param for scans
* Support usage of scan meta param binaryLinks inside Options definition


## 1.0.*

### Changed
* Node JS and dependencies updates "node": ">= 8.12.0"


## 0.3.*

### Changed
* Improve variable usage and tasks migration
* Support usage of scan meta params: branch and tag inside Options definition
* Skip npmDependency without names
* Update travis config
* Update dependency to resolve vulnerabilities


## 0.2.*

### Added
* option **--config**. It is similar to credentials, but it will contain any config information.
* option **--url**. It is similar to baseUrl.
* option **--apiKey** and **--userName** so it will be unnecessary to create `.tsrc.json` file.
* options **--version** and **--help**.
* options shortcut.

### Changed
* Added proxy support and config
* Update travis config
* Updated README.md with `app.trustsource.io`
* Updated default url to `app.trustsource.io`
* Added windows support
* Fixed json

### Removed
* options: **--credentials** and **--credentialsFile** instead you should use **--config**.
* option **--baseUrl** instead you should use **--url**.
