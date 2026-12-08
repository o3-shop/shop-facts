# Change Log for O3-Shop facts

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/ ).
and this project adheres to [Semantic Versioning](http://semver.org/ ).

## [unreleased]

### Added
- Public layout: `Facts::isPublicLayout()` detects a project that keeps the shop in `vendor/o3-shop/shop-ce` and
  serves `public/`. `getSourcePath()`, `getOutPath()` and the new `getPublicPath()`, `getModulesPath()`,
  `getThemesPath()` and `getLogsPath()` follow the layout; `ConfigFile`'s source path points at the shop code in
  `vendor/` there. The legacy `source/` layout is unchanged.

## [v1.0.2] - 2023-03-31

### Fixed
- fix PHP 8.2 deprecation notice issues

## [v1.0.1] - 2023-03-22

### Fixed
- prevent deprecation notice because of dynamic property

## [v1.0.0] - 2023-03-05

# [O3-Shop]

> All changes from this moment on will be published as O3-Shop.
> Earlier code components were created by OXID eSales AG and published under the GNU General Public License v3.0.

> The version number is reset to 1.0.0. All references to version numbers refer to the new versioning.

* * * * * * * * * *

## [2.4.0] - 2021-04-12

### Deprecated

`OxidEsales\Facts::getMigrationPaths` method

## [2.3.2] - 2020-03-19

### Added

- Add `getCommunityEditionRootPath` to get community edition root path

### Fixed

- Fixed naming of required components [PR-3](https://github.com/OXID-eSales/oxideshop-facts/pull/3)

## [2.3.1] - 2018-12-03

### Changed

- Exclude tests from dist-packages [PR-2](https://github.com/OXID-eSales/oxideshop-facts/pull/2)

## [2.3.0] - 2018-05-24

### Added

- `Facts::getShopUrl()`

[2.3.0]: https://github.com/OXID-eSales/oxideshop-facts/compare/v2.2.0...v2.3.0

## [2.2.0] - 2018-03-29

### Added

- `Facts::getDatabasePort()`

[unreleased]: https://gitlab.o3-shop.com/o3/shop-facts/-/compare/v1.0.2...b-1.x
[v1.0.2]: https://gitlab.o3-shop.com/o3/shop-facts/-/compare/v1.0.1...v1.0.2
[v1.0.1]: https://gitlab.o3-shop.com/o3/shop-facts/-/compare/v1.0.0...v1.0.1
[v1.0.0]: https://gitlab.o3-shop.com/o3/shop-facts/-/tags/v1.0.0
[O3-Shop]: https://www.o3-shop.com/
[2.4.0]: https://github.com/OXID-eSales/oxideshop-facts/compare/v2.3.2...v2.4.0
[2.3.2]: https://github.com/OXID-eSales/oxideshop-facts/compare/v2.3.1...v2.3.2
[2.3.1]: https://github.com/OXID-eSales/oxideshop-facts/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/OXID-eSales/oxideshop-facts/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/OXID-eSales/oxideshop-facts/compare/v2.1.0...v2.2.0
