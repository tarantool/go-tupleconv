# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

### Changed

### Fixed

- `StringToDatetimeConverter` now reads negative and extended years emitted
  by `DatetimeToStringConverter` with either a numeric offset or a named timezone.

## [v2.0.0] - 2026-10-29

The release updates the module to v2 and the `go-tarantool` connector to v3.

### Changed

- Bump `go-tarantool` dependency to `v3`: the converters produce and accept
  the `datetime`, `decimal` and `uuid` types of `go-tarantool/v3`.
- The module path is `github.com/tarantool/go-tupleconv/v2`.
- Go 1.24 or newer is required, as `go-tarantool/v3` requires it.

### Fixed

- `Mapper.Map` panicked on a tuple longer than the converters list, when the
  default converter was set to nil. A nil default converter now means there
  is no default converter.
- `Mapper.Map` panicked on a nil converter in the converters list. It returns
  an error now.

## [v1.1.0] - 2026-04-14

The release allows to parse `any` to slices and arrays. 

### Changed

- `StringToMapConverter` and `StringToSliceConverter` parse "null" strings to strings.

### Fixed

- `GetAnyConverter`: don't parse any to slices and arrays. 

## [v1.0.0] - 2024-10-09

The release updates `go-tarantool` connector from `v1` to `v2`.

### Changed

- Bump `go-tarantool` dependency to `v2` (#6).

## [v0.1.0] - 2023-09-08

### Changed

- Time formats, supported by `StringToDatetimeConverter`. Now there are two
  supported formats:
   - With numeric tz offset: `2006-01-02T15:04:05.999999999-0700`
   - With tz name: `2006-01-02T15:04:05.999999999 Europe/Moscow`

### Added

- `DatetimeToStringConverter`: converter from `datetime.Datetime` to string
  with a format similar to that supported by `StringToDatetimeConverter`.
- `IntervalToStringConverter`: converter from `datetime.Interval` to string
  with a format similar to that supported by `StringToIntervalConverter`.
