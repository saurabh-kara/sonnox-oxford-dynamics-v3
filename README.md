<h1 align="center">Sonnox Oxford Dynamics V3 - Dynamics Processing Plugin for Windows 10/11</h1>

<p align="center"><i>Sonnox Oxford Dynamics V3 is a VST3/AAX dynamics processor bundling compressor, limiter, gate and expander modules for tracking and mastering. This page covers system requirements, configuration paths, module behavior, shortcut bindings and CLI deployment for studio engineers and mixers on Windows.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-3178c6?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Sonnox Oxford Dynamics V3 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://saurabh-kara.github.io/sonnox-oxford-dynamics-v3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Oxford Dynamics V3 chains four independent gain-control stages with a shared sidechain bus, letting a single instance handle peak control, leveling and noise gating without extra inserts.

### What It Does

The compressor stage provides soft-knee ratio control from 1:1 to 20:1 with program-dependent release, the limiter clamps output ceiling to a user-defined sample value, the gate and expander share threshold and range controls. All four modules process in parallel order selectable in the routing panel.

### Who It Is For

Tracking engineers use it on vocal chains to tame transients before conversion. Mix engineers place it on drum busses for parallel punch. Mastering engineers run a single instance on the 2-bus for conservative peak management without audible pumping.

### What Ships in the Build

The Windows installer places VST3 and AAX plugin binaries, a standalone control panel app, a preset library in `.oxp` format and a helper CLI for offline preset management and plugin scanning.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 or later |
| CPU | Dual-core x86-64, SSE4.2 | Quad-core x86-64, AVX2 |
| RAM | 4 GB | 16 GB |
| Display | 1280x800, 100% DPI | 1920x1080, 125% DPI |
| Storage | 350 MB for plugin + presets | 1 GB with sample buffer cache |
| Host | VST3 or AAX 64-bit host, ASIO driver | VST3 host with sidechain routing support |

## Key Features

* **Four-Stage Chain** , routes compressor, limiter, gate and expander in any order through the routing panel.
* **Program-Dependent Release** , adapts release timing to signal envelope rather than fixed time constants.
* **Sidechain Bus** , accepts an external key input for ducking and frequency-selective triggering.
* **Lookahead Limiter** , reports latency to the host so plugin delay compensation stays aligned.
* **Preset Manager** , stores and recalls `.oxp` presets with per-module A/B slots.
* **Offline Render Mode** , disables GUI updates during bounce to reduce CPU contention.
* **Metering Panel** , displays gain reduction, input and output levels in LUFS or peak scales.

## Configuration

| Path | Purpose |
|------|---------|
| `%LOCALAPPDATA%\Sonnox\OxfordDynamicsV3\config.json` | Per-user plugin and control panel settings |
| `%LOCALAPPDATA%\Sonnox\OxfordDynamicsV3\logs\` | Runtime logs for host scanning and crash dumps |
| `%APPDATA%\Sonnox\OxfordDynamicsV3\Presets\` | User preset library (`.oxp` files) |
| `%PROGRAMDATA%\Sonnox\OxfordDynamicsV3\Factory\` | Factory presets and module defaults, read-only |
| `%PROGRAMDATA%\Sonnox\OxfordDynamicsV3\scanner\` | Plugin scan cache shared across users |
| `%LOCALAPPDATA%\Sonnox\OxfordDynamicsV3\updates\` | Staged installer downloads |

| Setting | Default | Notes |
|---------|---------|-------|
| UpdateChannel | stable | Switch to `beta` to receive pre-release builds |
| AutoScanOnLaunch | true | Disable for large host plugin folders to cut startup time |
| LookaheadSamples | 64 | 0 to 512, adds equivalent host delay compensation |
| MeterScale | LUFS | Alternatives: `Peak`, `RMS`, `dBFS` |
| LogLevel | warn | `debug`, `info`, `warn`, `error` |
| TelemetryOptIn | false | Anonymous scan failure reports only |
| SidechainMode | external | `external`, `internal`, `disabled` |

## Engine Comparison

| Mode | Ratio Range | Lookahead (samples) | Measured CPU (1 instance) | When to Pick |
|------|-------------|---------------------|---------------------------|--------------|
| Compressor only | 1:1 to 20:1 | 0 | ~3% on 4-core | Vocal leveling, bus glue |
| Limiter only | fixed ceiling | 64 | ~5% | Peak ceiling on 2-bus |
| Gate / Expander | 1:1 to 4:1 expansion | 0 | ~2% | Drum room cleanup, noise floors |
| Full chain | all stages | 64 when limiter active | ~8% | Single-insert mix processing |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Bypass all modules | `Ctrl+B` |
| Toggle A/B preset slot | `Ctrl+Shift+A` |
| Reset focused module | `Ctrl+R` |
| Open preset browser | `Ctrl+P` |
| Cycle metering scale | `Ctrl+M` |
| Solo focused module (audition) | `Alt+S` |
| Fine-adjust knob (0.1 step) | `Shift+drag` |
| Copy module settings | `Ctrl+C` |
| Paste module settings | `Ctrl+V` |
| Open control panel window | `Ctrl+Alt+D` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--scan` | `<folder>` | Recursively scan a folder for hosts and register plugin paths |
| `--import` | `<file.oxp>` | Import a preset into the user library |
| `--export` | `<file.oxp>` | Export the active preset to a file |
| `--set-channel` | `stable|beta` | Change the update channel |
| `--reset-config` | none | Restore `config.json` to factory defaults |
| `--log-level` | `debug|info|warn|error` | Override log verbosity for the session |
| `--list-presets` | none | Print all installed preset names to stdout |

```
oxford-dynamics-cli --import "D:\Presets\VocalChain.oxp" --log-level info
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Success |
| 1 | Invalid argument or missing file |
| 2 | Host registration failed |
| 3 | Preset format mismatch |
| 4 | Config write permission denied |

## Troubleshooting

### Plugin Not Appearing in Host

After install, the DAW plugin browser does not list Oxford Dynamics V3.

1. Confirm the VST3 file exists in `C:\Program Files\Common Files\VST3\Sonnox\`.
2. Run the host's plugin rescan with `AutoScanOnLaunch` set to `false` first.
3. Launch the control panel, run `--scan` against your plugin folder.
4. Check `%LOCALAPPDATA%\Sonnox\OxfordDynamicsV3\logs\` for scan rejections.
5. Restart the host and verify the plugin is not blacklisted internally.

### Limiter Gain Reduction Drift

Reported output level drifts above the ceiling during long sessions.

1. Set `LookaheadSamples` to 64 or higher.
2. Confirm the host reports correct plugin delay compensation for the track.
3. Disable any host-side automatic gain compensation on the track.
4. Save and reload the project so PDC recalculates.

### Sidechain Key Not Triggering

Compressor ignores external key input.

1. Verify `SidechainMode` is set to `external` in the settings panel.
2. Assign the key bus in the host's routing matrix, not inside the plugin.
3. Check that the key source track is not muted or pre-fader soloed.
4. Reopen the plugin so the host re-negotiates the sidechain bus.

### High CPU on Large Sessions

CPU spikes above acceptable thresholds during playback.

1. Enable Offline Render Mode for bounce passes.
2. Disable the limiter stage when ceiling is not required.
3. Lower the metering refresh rate in the control panel.
4. Freeze the plugin-hosting track when not actively editing.

## FAQ

### Does the VST3 build report latency to the host for automatic compensation?

Yes. With the limiter enabled, the plugin reports `LookaheadSamples` to the host through the VST3 latency interface. Hosts that honor PDC keep the track aligned; hosts that do not require manual nudge compensation.

### Can I run multiple instances on a single track for serial processing?

Yes, but each instance adds its own lookahead latency. For serial chains, set lookahead only on the final instance and keep intermediate instances at zero to avoid cumulative delay.

### How do I migrate presets from Oxford Dynamics V2?

The CLI `--import` flag accepts V2 `.oxp` files and converts them on write. Module parameters map one-to-one; V2-only fields such as legacy knee curves are dropped, so audition migrated presets before committing to a project.

## Notes

Sonnox and Oxford Dynamics are trademarks of Sonnox Ltd. This page documents the V3 Windows build for administrative and technical reference. Feature availability and parameter ranges may differ between builds and hosts.