# Disable Wait Runtime

A lightweight SKSE plugin for **Skyrim Special Edition / Anniversary Edition** that disables Skyrim's native **Wait** action during normal gameplay while preserving the vanilla `Wait` key mapping for UI mods that reuse it.

The plugin does **not** replace `controlmap.txt`, does not require an ESP, and does not store persistent data in your save.

> **Current project version: 0.4.0.**  
> Version 0.4.0 restructures the repository documentation and project memory. Runtime behavior is intentionally unchanged from the manually validated 0.3.3 implementation.

## Features

- Prevents the native **Wait** action from reaching Skyrim's gameplay/menu handlers.
- Preserves Skyrim's `Wait` control mapping instead of setting it to unmapped.
- Keeps the default `T` mapping available to UI mods such as RaceMenu that query the vanilla Wait binding.
- Leaves the physical key code intact for other SKSE hotkey mods.
- Uses CommonLib/SKSE event APIs only; no executable code hook or trampoline is installed.
- Does not replace or patch `controlmap.txt`.
- Does not affect sleeping in beds.
- No ESP or ESL.
- No Papyrus scripts.
- No persistent save-game data.
- Safe to uninstall.

## How it works

Disable Wait Runtime leaves `RE::ControlMap` untouched.

When SKSE reports `kInputLoaded`, the plugin registers an input filter with `BSInputDeviceManager` and places it before Skyrim's native input handlers. During normal unpaused gameplay, a transient button event whose user event is `Wait` is renamed before the native handlers process it.

The physical key code and the actual Wait mapping are not changed. While a pausing menu is active, the plugin leaves the Wait user event untouched. This is important for UI mods such as RaceMenu, whose **Choose Texture** action can reuse Skyrim's Wait binding.

The detailed implementation and historical rationale are documented in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/DECISIONS.md](docs/DECISIONS.md), and [docs/MEMORY.md](docs/MEMORY.md).

## Requirements

### Users

- Skyrim Special Edition / Anniversary Edition
- SKSE64
- Address Library for SKSE Plugins

**Skyrim VR is not supported by the current build manifest.**

### Developers

- Windows
- Visual Studio / MSVC with the C++ desktop workload
- CMake 3.21+
- vcpkg
- CommonLibSSE-NG, resolved through `commonlibsse-ng-flatrim`

## Installation

Install the release archive with Vortex or another mod manager.

The archive contains:

    SKSE/
    └── Plugins/
        └── DisableWaitRuntime.dll

Launch Skyrim through SKSE or your normal Skyrim Together setup.

## Configuration and usage

There is nothing to configure.

Keep Skyrim's Wait action assigned normally (for example to the default `T` key). During gameplay, Disable Wait Runtime prevents the native Wait action from being processed while keeping that binding available to compatible UI mods and the physical key available to other hotkey systems.

## Compatibility

The current architecture was introduced in 0.3.3 after a RaceMenu incompatibility was reported with the older unbinding approach.

Known design points:

- RaceMenu's Wait-bound UI use is preserved while its pausing menu is active.
- Mods that read the physical key code can still use the key.
- A gameplay input sink that runs after Disable Wait Runtime and specifically requires `userEvent == "Wait"` will instead see the consumed event name.
- Non-pausing menus that reuse Wait have not been exhaustively tested.

See [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md) for historical regressions and current limitations.

## Building and packaging

Set `VCPKG_ROOT` to your vcpkg installation and run:

    build_release.bat

Expected outputs:

    package/
    └── SKSE/
        └── Plugins/
            └── DisableWaitRuntime.dll

    dist/
    └── Disable-Wait-Runtime-v0.4.0.zip

The ZIP itself contains only the deployable `SKSE/` tree.

Full setup and debugging instructions are in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Testing

There are currently no automated tests or CI workflows.

The reference validation is an in-game manual test covering native Wait suppression, the shared physical key, RaceMenu, and sleeping. Version 0.3.3 was reported by the maintainer as building and working in the target environment.

Do not treat 0.4.0 as runtime-revalidated until the manual test has been rerun after pulling the documentation/version update.

See [docs/TESTING.md](docs/TESTING.md).

## Versioning

`VERSION` is the source of truth.

Project policy:

- bug fixes and minor feature additions increment the third number;
- substantial structural changes increment the second number and reset the third number.

CMake, the plugin log version, and release ZIP name derive from `VERSION`. Package metadata and documentation must be updated with it.

See [CHANGELOG.md](CHANGELOG.md) for the version history.

## Project documentation

Development agents should start with [AGENTS.md](AGENTS.md).

Detailed documentation:

- [Documentation index](docs/INDEX.md)
- [Persistent project memory](docs/MEMORY.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Technical decisions](docs/DECISIONS.md)
- [Requirements](docs/REQUIREMENTS.md)
- [Current status](docs/STATUS.md)
- [Known issues](docs/KNOWN_ISSUES.md)
- [Roadmap](docs/ROADMAP.md)
- [Development guide](docs/DEVELOPMENT.md)
- [Testing](docs/TESTING.md)
- [Handover](docs/HANDOVER.md)

## Uninstallation

Remove the mod and restart Skyrim.

Disable Wait Runtime does not persistently modify controls or save data. No save cleaning is required.

## License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE).
