# Changelog

## [0.1.3] - 2026-12-30

_Previous tag added to incorrect commit. v0.1.3 is to fix this._

### Changed
- Bump nixpkgs revision.
- Use Python v3.14 by default.

## [0.1.2] - 2026-12-30

### Added

- Add `mainProgram` to meta attribute set in flake.nix ([#05](https://github.com/jeslie0/npm-lockfile-fix/pull/8)).
- Add support for handling versions with a leading "v" or "version" string ([#09](https://github.com/jeslie0/npm-lockfile-fix/pull/9)).
- Add support for custom indentation levels ([#07](https://github.com/jeslie0/npm-lockfile-fix/pull/7)).

### Changed

- Use requests session for persistent connection, to fix issues that can occur on large files. ([#06](https://github.com/jeslie0/npm-lockfile-fix/pull/6)).

## [0.1.1] - 2024-10-09

### Added

- Add command line interface.
- Add ability to output json to cout or a new file.
- Add option to ignore packages containing a resolved entry ([#05](https://github.com/jeslie0/npm-lockfile-fix/issues/5)).

## [0.1.0] - 2023-10-15

_First release._

[0.1.2]: https://github.com/jeslie0/npm-lockfile-fix/releases/tag/v0.1.3
[0.1.2]: https://github.com/jeslie0/npm-lockfile-fix/releases/tag/v0.1.2
[0.1.1]: https://github.com/jeslie0/npm-lockfile-fix/releases/tag/v0.1.1
[0.1.0]: https://github.com/jeslie0/npm-lockfile-fix/releases/tag/v0.1.0
