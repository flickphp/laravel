# Changelog

All notable changes to `laravel` will be documented in this file

## v1.0.1 - 2026-12-18

### Potentially Breaking Changes

- `LaravelSession::NAMESPACE` is renamed to `SESSION_KEY`. A class that extends `LaravelSession` and reads the constant needs the new name.

#### What's Changed

- Fixed a PHP 8.6 deprecation warning from `LaravelSession`.
- Added PHP 8.6 to the versions the package is tested on, with Laravel 13. Laravel 12 doesn't run on PHP 8.6.

## v1.0.0 - 2026-08-25

- First release. Requires Laravel 12 or 13 and `flickphp/flick` ^1.0.
