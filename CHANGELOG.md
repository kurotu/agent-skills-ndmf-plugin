# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-10

### Added

- Guidance for plugins that depend on Modular Avatar
  (`references/modular-avatar-dependency.md`): what in Modular Avatar is
  stable to build on, `vpmDependencies` and asmdef setup, generating Modular
  Avatar components from a pass, and prefabs that are part of the plugin.
  Verified against Modular Avatar 1.19.3.
- Platform declarations (`[RunsOnAllPlatforms]`, `[RunsOnPlatforms]`, NDMF
  1.8.0+): a plugin's passes run only for VRChat builds unless the plugin
  declares other platforms.

### Changed

- The MA Parameters example now configures the generated Menu Item through
  the `PortableControl` API instead of the `Control` field that Modular Avatar
  plans to remove in 2.0.

## [0.1.0] - 2026-11-23

Initial release.
