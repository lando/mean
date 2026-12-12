## {{ UNRELEASED_VERSION }} - [{{ UNRELEASED_DATE }}]({{ UNRELEASED_LINK }})

## v1.5.1 - [December 12, 2026](https://github.com/lando/mean/releases/tag/v1.5.1)

* Updated to [@lando/mariadb@1.8.0](https://github.com/lando/mariadb/releases/tag/v1.8.0) for MariaDB 11.8 support
* Updated to [@lando/node@1.7.0](https://github.com/lando/node/releases/tag/v1.7.0) for Node.js 24–26 support and restored Yarn on Node.js 26
* Updated to [@lando/postgres@1.6.1](https://github.com/lando/postgres/releases/tag/v1.6.1) for PostgreSQL 17 support
* Fixed MySQL 8.2+ startup failure by replacing removed `expire_logs_days` with `binlog_expire_logs_seconds`
* Fixed `mysql:8` startup failure by using the MySQL 8 config instead of the 5.7 config
* Updated to [@lando/mysql@1.6.1](https://github.com/lando/mysql/releases/tag/v1.6.1)

## v1.5.0 - [September 4, 2025](https://github.com/lando/mean/releases/tag/v1.5.0)

* Switched images to [bitnamilegacy](https://github.com/bitnami/containers/issues/83267) namespace
* Updated to [@lando/mariadb@1.7.0](https://github.com/lando/mariadb/releases/tag/v1.7.0)
* Updated to [@lando/mongo@1.4.0](https://github.com/lando/mongo/releases/tag/v1.4.0)
* Updated to [@lando/mysql@1.6.0](https://github.com/lando/mysql/releases/tag/v1.6.0)
* Updated to [@lando/node@1.5.0](https://github.com/lando/node/releases/tag/v1.5.0)
* Updated to [@lando/postgres@1.5.0](https://github.com/lando/postgres/releases/tag/v1.5.0)

## v1.4.3 - [December 6, 2024](https://github.com/lando/mean/releases/tag/v1.4.3)

* Updated the version index.md to get Docuverse page to build correctly.

## v1.4.2 - [December 4, 2024](https://github.com/lando/mean/releases/tag/v1.4.2)

* Updated to [@lando/vitepress-theme-default-plus@v1.1.0-beta.24](https://github.com/lando/vitepress-theme-default-plus/releases/tag/v1.1.0-beta.24).

## v1.4.1 - [November 4, 2024](https://github.com/lando/mean/releases/tag/v1.4.1)

* Updated to [@lando/vitepress-theme-default-plus@v1.1.0-beta.18](https://github.com/lando/vitepress-theme-default-plus/releases/tag/v1.1.0-beta.18).

## v1.4.0 - [October 25, 2024](https://github.com/lando/mean/releases/tag/v1.4.0)

* Updated release process to generate an edge release when stable releases are created.

## v1.3.0 - [September 30, 2024](https://github.com/lando/mean/releases/tag/v1.3.0)

* Updated lando/mariadb to v1.5.0.
* Updated lando/mysql to v1.3.0.

## v1.2.0 - [March 8, 2024](https://github.com/lando/mean/releases/tag/v1.2.0)
  * Updated to latest database services.

## v1.1.0 - [March 6, 2024](https://github.com/lando/mean/releases/tag/v1.1.0)

### Fixes

* Improved `database` selection for purposes of `config` loading, fixes some `database` bootup issues when the `database` type is overriden downstream
* Added config file handling for mysql/mariadb.

## v1.0.0 - [December 7, 2023](https://github.com/lando/mean/releases/tag/v1.0.0)

* Dialed fully for `lando update`

## v0.8.0 - [July 3, 2023](https://github.com/lando/mean/releases/tag/v0.8.0)

* Removed bundle-dependencies and version-bump-prompt from plugin.
* Updated package to use prepare-release-action.
* Updated documentation to reflect new release process.

## v0.7.0 - [December 12, 2022](https://github.com/lando/mean/releases/tag/v0.7.0)

* Added bundle-dependencies to release process.
* Fixed bug in plugin dogfooding test.

## v0.6.0 - [September 7, 2022](https://github.com/lando/mean/releases/tag/v0.6.0)

## v0.5.1 - [January 28, 2022](https://github.com/lando/mean/releases/tag/v0.5.1)

Lando is **free** and **open source** software that relies on contributions from developers like you! If you like Lando then help us spend more time making, updating and supporting it by [contributing](https://github.com/sponsors/lando).

* Fix missing util defintions for custom databases [#2](https://github.com/lando/mean/issues/2)

## v0.5.0 - [January 10, 2022](https://github.com/lando/mean/releases/tag/v0.5.0)

Lando is **free** and **open source** software that relies on contributions from developers like you! If you like Lando then help us spend more time making, updating and supporting it by [contributing](https://github.com/sponsors/lando).

* Initial Release
