# Changelog

## [Unreleased]

### Changed

- The package now requires Python 3.12 or later, Django 5.2.17 or later
  within the 5.x or 6.x series, and Django REST framework 3.18 or later
  within the 3.x series.

### Fixed

- Resolve the configured API exception parser on each lookup so changes
  to Django settings take effect without clearing a cache.
- Format the `Retry-After` response header as an integer number of seconds.
- Pass the original exception to the logger when handling an unexpected
  error so the traceback is preserved.

## [0.1.0] - 2021-11-09

### Added

- Initial release of the Django REST framework exception handler with
  type-based dispatch using `functools.singledispatch`.
- Support for registering custom handlers and configuring the parser for
  REST framework API exceptions.

[Unreleased]: https://github.com/skarzi/drf-exception-dispatcher/compare/0.1.0...main
[0.1.0]: https://github.com/skarzi/drf-exception-dispatcher/tree/0.1.0
