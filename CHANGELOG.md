# Changelog

## Unreleased

### Added

- Support Julia 1.14, also the optimized build, the juliaup channel `1.14+opt`: CI tests it on Ubuntu, with its release candidate until 1.14.0 is out.
- Default manifests for Julia 1.13 and 1.14.

### Changed

- `bin/update_default_manifests` uses the channel `<version>+opt` of a Julia version if only that one is installed.

## KitePodModels v0.4.4 - 2026-12-28

### Changed

- Allow `KiteUtils` 0.15. The KCU model reads settings only, so the new sign of the heading and the course does not reach this package.

## KitePodModels v0.4.3 - 2026-11-14

### Changed

- Allow `KiteUtils` 0.14. The KCU model reads settings only, so none of that release's changes reach this package.
- The tests and examples plot with MakieControlPlots instead of ControlPlots, so they need no Python or Matplotlib.

## KitePodModels v0.4.2 - 2026-09-14

### Changed

- Allow `KiteUtils` 0.13 next to 0.12. The KCU model reads settings only, so
  none of the frame changes of that release reach this package.
- Allow Julia 1.13.

## KitePodModels v0.4.1 - 2026-08-12

### Changed

- Bump `KiteUtils` to 0.12.
