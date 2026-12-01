# Changelog

Changes are grouped by Git tag, newest first. Historical dates are the dates
of the tagged commits, not necessarily the GitHub release publication dates.
Each comparison links to the complete commit and file history, including
dependency updates and maintenance changes.

## v1.1.2 - 2026-12-01

### Added

- This changelog, covering every existing tag from `0.1.0-alpha` onward,
  linked from the README and documentation site.

### Fixed

- Pin formatting CI to Ubuntu 24.04, where the configured `clang-format-14`
  package is available. Ubuntu 26.04, now used by `ubuntu-latest`, no longer
  provides it.

[All changes since v1.1.1](https://github.com/ipa-vsp/docker_envs/compare/v1.1.1...v1.1.2)

## v1.1.1 - 2026-12-01

### Changed

- Keep only documentation, formatting, staged ROS image publication and GHCR
  cleanup workflows; remove regression, builder-image, AppImage and archived
  workflows.
- Publish ROS images on the first day of each month at 03:00 UTC, or manually,
  instead of building on pushes and pull requests.
- Run regression tests and AppImage packaging locally; Git tags no longer
  upload AppImage assets.
- Refresh README CI badges, workflow guides and published image documentation.
- Replace old ROS image aliases in Compose examples with maintained
  `<ubuntu>-<ros>[-moveit]` tags. Keep locally built MuJoCo and RL images in
  the local `docker_envs` namespace.
- Correct the legacy PyTorch tag to the existing `cuda12.6-torch2.6` image.

[All changes since v1.1.0](https://github.com/ipa-vsp/docker_envs/compare/v1.1.0...v1.1.1)

## v1.1.0 - 2026-11-06

### Changed

- Limit supported ROS distributions to Rolling, Lyrical, Jazzy and Humble;
  document their Ubuntu versions and image publication matrix.
- Create `/opt/venv` only for MuJoCo, Isaac Sim, Isaac Lab and cuRobo stacks.
  Pure ROS images use system Python.
- Stop publishing PyTorch images through CI; retain the local build script.

### Fixed

- Fix GHCR cleanup handling, regression checks and strict documentation builds.
- Document registry caches, intermediate-stage cleanup and publication behavior.

[All changes since v1.0.2](https://github.com/ipa-vsp/docker_envs/compare/v1.0.2...v1.1.0)

## v1.0.2 - 2026-11-03

### Fixed

- Fix packaged AppImage startup.
- Isolate system-command libraries from the packaged GUI's library environment.

[All changes since v1.0.1](https://github.com/ipa-vsp/docker_envs/compare/v1.0.1...v1.0.2)

## v1.0.1 - 2026-10-25

### Added

- ARM image builds and multi-architecture ROS publication.
- Sphinx documentation site, UID/GID guidance and cross-platform GUI guides.
- cuRobo GPU motion-generation layer and shared Python environment management.
- Zed SSH container support, Windows SSH examples and macOS GUI/VNC examples.
- CANopen build, patching and validation helpers.
- Claude plugins, Node.js agent tools and related container setup.

### Fixed

- Remove the bundled workspace and correct permissions for mounted workspaces.
- Update Compose examples, GUI stage selection and installation checks.

[All changes since v1.0.0](https://github.com/ipa-vsp/docker_envs/compare/v1.0.0...v1.0.1)

## v1.0.0 - 2026-09-15

### Added

- Cross-platform environment creator with a shared staged-build library,
  interactive shell and Windows builders, and Compose templates.
- PySide6 graphical image builder with build planning, streamed logs, local
  image management and container lifecycle controls.
- Isaac Sim and Isaac Lab workflows, source refs, physics/visualization
  selection, MuJoCo and CUDA stack options.
- ROS Jazzy support, staged ROS and PyTorch publication, and GHCR cleanup.
- Development-account UID/GID configuration, persistent container modes,
  shell completion and colorized workspace output.
- Claude Code installation and shared configuration, plus Graphify installation
  and validation in development images.

### Changed

- Refactor Dockerfiles and installation scripts for reusable layers, caching
  and consistent permissions.
- Expand Linux, Windows and macOS Compose examples and development-container
  configurations.
- Retire older KUKA, TurtleBot3, Azure and Franka configurations from active use.
- Update GitHub Actions and pre-commit dependencies throughout this release.

[All changes since 1.0-beta](https://github.com/ipa-vsp/docker_envs/compare/1.0-beta...v1.0.0)

## 1.0-beta - 2023-11-02

### Added

- GitHub Container Registry image publication.
- Composed CANopen and Denso workspace examples.
- CUDA and Isaac Humble environment recipes.

### Changed

- Improve workspace creation, `rosdep` dependency discovery, package manifest
  handling and source version resolution.
- Refine user setup, shell configuration, entrypoints and image build triggers.
- Update formatting hooks and CI dependencies.

[All changes since 0.2.0-alpha](https://github.com/ipa-vsp/docker_envs/compare/0.2.0-alpha...1.0-beta)

## 0.2.0-alpha - 2023-09-06

### Added

- Workspace builder image and dependency-installation script.
- Separate formatting workflows and retained older PyTorch recipes.

### Changed

- Reorganize older robot, platform and Docker Hub recipes into deprecated
  directories.
- Refine workspace installation, dependency resolution, permissions, README
  badges and build configuration.

[All changes since 0.1.0-alpha](https://github.com/ipa-vsp/docker_envs/compare/0.1.0-alpha...0.2.0-alpha)

## 0.1.0-alpha - 2023-08-15

### Added

- Initial tagged collection of ROS development images, build/run scripts,
  Compose examples and development-container templates.
- ROS navigation, MoveIt, KUKA, TurtleBot3, Jetson and Isaac ROS recipes.
- NVIDIA GPU integration and PyTorch image recipes.
- Image-build CI, pre-commit formatting, badges and usage documentation.

[Complete history through 0.1.0-alpha](https://github.com/ipa-vsp/docker_envs/commits/0.1.0-alpha)
