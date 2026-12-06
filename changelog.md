# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

* * *

## [Unreleased]

### Added

- Documented that MatchBox runs this driver natively, with the same settings and defaults, in a new `MatchBox` readme section.

## [1.6.0] - 2025-12-05

### Added

- Integration tests with live db testing using a docker compose file and GitHub Actions
- If `instanceName` is provided, then detect the port usage or ignore it, due to dynamic port being used by SQL Server
- Updates to build for Gradle 9 coming.
- Added support for BoxLang 1.6.0
- Updated all CI Actions
- Updated the driver to 13.2.0.jre11-preview

* * *

## [1.4.0] - 2025-07-16

### Added

- Use maven for BoxLang dependencies

### Updated

- Bump com.microsoft.sqlserver:mssql-jdbc from 12.10.1.jre11 to 13.1.0.jre11-preview
- Gradle wrapper to 8.14.1

* * *

## [1.3.0] - 2025-06-24

### Updated

- Bumps com.microsoft.sqlserver:mssql-jdbc from 12.6.1.jre11 to 12.10.1.jre11.

* * *

## [1.1.0] - 2024-11-25

### Fixed

- Added URI delimiter that was missing from URIs
- Github Actions Consolidation

* * *

## [1.0.0] - 2024-06-13

===

- First iteration of this module

[unreleased]: https://github.com/ortus-boxlang/bx-mssql/compare/v1.6.0...HEAD
[1.6.0]: https://github.com/ortus-boxlang/bx-mssql/compare/v1.4.0...v1.6.0
[1.4.0]: https://github.com/ortus-boxlang/bx-mssql/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/ortus-boxlang/bx-mssql/compare/v1.1.0...v1.3.0
[1.1.0]: https://github.com/ortus-boxlang/bx-mssql/compare/v1.1.0...v1.1.0
[1.0.0]: https://github.com/ortus-boxlang/bx-mssql/compare/154d0c931fe42b794f5e630bbe5c0099ebc09a7e...v1.0.0
