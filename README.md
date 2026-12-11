# Dynamic HUD

Dynamic HUD is a native F4SE plugin for **Fallout 4** that provides configurable visibility control for individual HUD elements, Power Armor HUD groups, button hints, and supported custom/modded HUD elements.

Dynamic HUD controls visibility policy only. When it releases suppression, Bethesda or the source mod remains responsible for normal rendering, content, animation, and fades.

## Features

- Control for **30 normal HUD elements**
- Control for **7 logical Power Armor HUD groups**
- Independent **Button Hints** suppression for Pip-Boy, workbench, VATS, and other menu contexts
- Discovery and control of supported **custom/modded HUD elements**
- **15 Show While conditions**
- Per-element **hide delay**
- Per-element **hotkeys**
- Synchronized toggle state when multiple elements share the same hotkey binding
- Native configuration through **F4SE Menu Framework** when installed
- Classic configuration through **Mod Configuration Menu** when installed

## Requirements

The installed mod requires matching versions of:

| Requirement | Purpose |
| --- | --- |
| Fallout 4 | Supported game runtime |
| F4SE | Native plugin loader/runtime interface |
| Address Library for F4SE Plugins | Runtime address resolution |

Address Library is a **runtime dependency**, not a build dependency.

For in-game configuration, Dynamic HUD supports either or both of these optional frontends:

| Optional frontend | Behavior |
| --- | --- |
| F4SE Menu Framework | Native Dynamic HUD pages registered directly by `DynamicHUD.dll` |
| Mod Configuration Menu | Classic MCM pages from the bundled MCM configuration |

Both frontends use the same Dynamic HUD settings and can coexist. F4SE Menu Framework is detected dynamically at runtime and is not a hard dependency.

## HUD Control

Each supported HUD element can leave Dynamic HUD control off, use a permanent visibility policy, or use automatic control through either supported configuration frontend.

Automatic mode can use any combination of the following **Show While** conditions:

- Weapon Drawn
- Weapon Holstered
- Aiming
- Sprinting
- Sneaking
- Combat
- VATS
- First Person
- Third Person
- Power Armor
- Radiation
- Low Health
- Low AP
- Activate
- Command

Each element can also use a hide delay and an optional hotkey.

**Control OFF** is passthrough. **HIDE** can suppress an element without replacing the native owner's positive-visibility decision. **HIDE / SHOW** may also make the native positive request where that HUD adapter supports one. For custom HUD entries, **SHOW / ALWAYS SHOW** releases suppression to the source mod.

## Power Armor HUD

The Power Armor HUD is exposed as seven logical groups:

- Ammo Display
- Armor Condition
- Compass
- Dashboard
- Dashboard Lights
- Gauges
- Visor / Shadow Effects

These groups use the live Power Armor scene rather than treating the complete `PowerArmorHUDMenu` as one visibility unit.

## Button Hints

Button Hints suppression is independently configurable for:

- Pip-Boy
- Armor, Chemistry, Cooking, Power Armor, and Weapons workbenches
- Workshop
- VATS
- Other menus

The feature targets the native button-hint holder and does not replace the underlying menus or input behavior.

## Configuration Frontends

When F4SE Menu Framework is installed, Dynamic HUD registers a native menu with **General**, alphabetized **HUD Elements**, **Power Armor**, and **Custom HUD Elements** pages. Settings are applied live through the same INI-backed settings path used by MCM.

The native frontend also exposes CustomElements directly, including live editing, hotkey capture, and the **Discover Modded HUD Elements** action. MCM remains fully supported and may be installed alongside F4SE Menu Framework.

## Custom HUD Elements

Use the native F4SE Menu Framework discovery button or the MCM **Discover Modded HUD Elements** hotkey while the relevant modded HUD elements are visible. Dynamic HUD performs a one-shot scan of active UI and writes disabled configuration INIs to:

```text
Data\MCM\Config\DynamicHUD\CustomElements
```

Discovery never overwrites an existing generated INI. Standalone custom menus produce one configuration entry per native menu. Newly generated files can be edited while the game is running and are live-reloaded through the existing MCM settings watcher.

A discovered entry is not automatically a suitable gameplay HUD target. See [CustomElements/README.txt](MCM/Config/DynamicHUD/CustomElements/README.txt) for configuration and safety guidance.

## Diagnostics

Dynamic HUD writes its optional diagnostic log to:

```text
Documents\My Games\Fallout4\F4SE\DynamicHUD.log
```

**Debug Log** and **Performance Telemetry** are available from the supported configuration frontends.

- Debug Log default: **Errors**
- Performance Telemetry default: **Disabled**

## Building from Source

The native plugin is intentionally self-contained for compilation.

### Build requirements

- 64-bit Windows-compatible development environment
- `clang-cl`
- `lld-link`

The plugin does **not** require CommonLib, the F4SE SDK, F4SE headers, Address Library files, or Windows SDK import libraries in order to compile and link. The required Fallout 4 / F4SE ABI declarations and linker import definitions are included in the repository.

Production compilation uses `/W4 /WX`; warnings are build failures. Reproducible compilation/linking uses `/Brepro` and `/timestamp:0`.

From the repository root:

```bat
Plugin\build_plugin.cmd
```

Or from inside `Plugin/`:

```bat
build_plugin.cmd
```

The build writes:

```text
Plugin\Built\DynamicHUD.dll
```

See [Plugin/README.txt](Plugin/README.txt) for detailed build and runtime-architecture documentation.

## Release Packaging

After building the plugin, create the installable archive directly from the repository contents with:

```bash
python package_release.py
```

The packager requires **Python 3.9 or newer** and writes a deterministic ZIP containing only:

```text
Data\F4SE\Plugins\DynamicHUD.dll
Data\MCM\Config\DynamicHUD\config.json
Data\MCM\Config\DynamicHUD\settings.ini
Data\MCM\Config\DynamicHUD\keybinds.json
Data\MCM\Config\DynamicHUD\CustomElements\README.txt
```

## Repository Layout

| Path | Contents |
| --- | --- |
| `Plugin/` | Native F4SE plugin source, build support, build script, and current DLL |
| `MCM/` | MCM configuration, defaults, keybind definition, and CustomElements documentation |
| `package_release.py` | Deterministic release-ZIP packager |
| `SHA256SUMS.txt` | SHA-256 checksums for repository files, excluding the manifest itself |

## Checksums

`SHA256SUMS.txt` contains SHA-256 hashes for the files distributed in this repository.

On systems with `sha256sum` available:

```bash
sha256sum -c SHA256SUMS.txt
```

## Third-Party Material

Fallout 4 and related game assets are property of Bethesda Softworks.

F4SE, Address Library, Mod Configuration Menu, and other third-party software remain subject to their respective licenses and permissions.
