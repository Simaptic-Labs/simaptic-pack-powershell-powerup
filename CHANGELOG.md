# Changelog

All notable changes to `simaptic-pack-powershell-powerup` are documented here, in the
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. Versions follow
[semver](https://semver.org): patch for a module fix, minor for a new module or
option, major for a removed or renamed module or a removed option.

## [1.0.3]

### Fixed

- Every module loads on Simaptic CE. In 1.0.1, 3 of its 8 modules were skipped at
  install, because they import the old `empire` package.

## [1.0.1]

### Changed

- `service_stager` and `service_exe_stager` build their `.bat` launcher with a module-local helper instead of instantiating the core `windows_launcher_bat` stager template; the output is unchanged. Needed so core can retire the stager templates.

## [1.0.0]

### Added

- Initial release: the `powershell-powerup` modules, split from Empire core.
