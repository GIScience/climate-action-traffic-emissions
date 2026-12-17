# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project mostly adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/compare/1.1.4...main)

### Changed

- Updated pandas to v3
- Update CI and dockerfile to simplify and correct poetry installing location
- Updated emission factors according to most recent data
- Updated climatoology to 7.6.1
- Updated plotly to v7

### Fix

- Use CoveredByGeomConstraint to limit the computations to the boundaries of Germany ([#67](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/work_items/67))
- Fix CI to use buildah instead of k8s

### Removed

- ohsome v1 support

### Added
- Artifact sources ([#78](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/work_items/78))

## [1.1.4](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/releases/1.1.4) - 2026-10-05

### Changed

- Update climatoology to 7.4.1

### Removed

- Remove approvaltests

### Fixed

- bloated docker image by using python-slim and only the required files
- only get necessary tags from Ohsome ([#68](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/work_items/68))
- Replace np.logspace by np.geomspace in `get_colors_legend` to avoid floating point errors ([#69](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/work_items/69))
- Make sure `color_series` only contains valid positive values ([#70](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/work_items/70))

## [1.1.3](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/releases/1.1.3) - 2026-09-10

### Added

Add AOI constraint to enable selection of AOIs in Germany only ([#66](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/work_items/66))

### Changed

- Update Climatoology to 7.4.0
- Remove check_aoi function as it is already controlled by front-end

## [1.1.2](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/releases/1.1.2) - 2026-08-26

### Changed

- Updated ohsome-py2 to use the latest ohsome v2 API schema

## [1.1.1](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/releases/1.1.1) - 2026-08-20

### Fixed

- updated ohsome-py2 for compatability with the latest ohsome v2 API release candidate

## [1.1.0](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/releases/1.1.0) - 2026-08-12

### Added

- Set `FEATURE_FLAG_OHSOME2=True` and `OHSOME_BASE_URL` to use ohsome API v2 for OSM data extraction instead of ohsome
  API v1 ([#47](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/merge_requests/47))

## [1.0.1](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/releases/1.0.1) - 2026-06-05

### Changed

- Speed up the tests using vcr cassette ([#43](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/work_items/43))
- Add limitation of plugin to Germany to plugin description ([#56](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/work_items/56))

## [1.0.0](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/releases/1.0.0) - 2026-04-30

### Added

- Add chart artifacts with mean emissions per area ([#28](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/issues/28))
- Add justification why we do not estimate traffic emissions for minor roads to methodology and artifact descriptions ([#41](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/work_items/41))
- Add limitations to methodology ([#27](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/issues/27))

### Changed

- Normalize legend colors logarithmically so the different values are better recognizable in the map ([#29](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/issues/29))
- Make plugin usable Germany-wide ([#24](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/issues/24))
- Update Climatoology to version 7.1.4
- Switch to a gradient boosting regression model to estimate traffic volume. Minor roads not included. ([#23](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/issues/23))
- Update methodology description with new traffic volume estimation method ([#36](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/issues/36))
- Update description files for the maps and traffic volume ([#46](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/work_items/46))
- Handle artifact count mismatch for different AOIs ([#35](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/work_items/35))
- Remove setlocale function to avoid translation error ([#42](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/work_items/42))
- Use hand-crafted simple raster to test mean population density calculation ([#44](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/work_items/44))

### Fixed

- Make sure computation does not fail if fields are missing in the gdf, raise error if gdf is empty ([#33](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/issues/33))
- Add minimum area for city districts to avoid slivers of administrative areas outside the AOI ([#32](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/issues/32))
- Fill gaps in administrative sub-areas of the AOI by getting areas from higher admin level ([#31](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/work_items/31))
- Rename AOI in emission charts if it has an administrative district with the same name ([#53](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/work_items/53))

### Removed

- all the shenanigans around accessing a private climatoology repository because that is now public

## [0.1.0](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/releases/0.1.0) - 2024-06-25

### Added

- Traffic volume estimation [#18](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/issues/18)
- Traffic emission estimation [#21](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/issues/21)
- Emission summary charts with mean emissions per road-km for city
  districts [#19](https://gitlab.heigit.org/climate-action/plugins/traffic-emissions/-/issues/19)