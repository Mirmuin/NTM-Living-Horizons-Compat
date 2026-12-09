The settings and NTM integration in this build target the fork:

- **HBM-NTM-Mirmain `1.0.27_X5778_H261`**
- Repository: [NTM-Space-Mirmain](https://github.com/Mirmuin/NTM-Space-Mirmain)

The addon is intended for Forge 1.7.10 with [UniMixins](https://github.com/LegacyModdingMC/UniMixins), Living Horizons, and the HBM-NTM fork installed.

## What it does

- Reads the current NTM celestial body using its dimension ID and `CelestialBody` data.
- Uses `CelestialBody.axialTilt` when no manual tilt override is configured.
- Applies the axial tilt to the sun direction returned by Living Horizons.
- Disables **Sun Glare**, **Sun Rays**, and **Light Shafts** in the detected NTM Orbit/Space dimension by default.

The Space dimension is detected using NTM's `SpaceConfig.orbitDimension`. Optional dimension IDs and provider-name tokens are also supported by the config.

## Installation

1. Install Minecraft Forge 1.7.10, UniMixins, Living Horizons, and HBM-NTM-Mirmain `1.0.27_X5778_H261`.
2. Put `NTM-Livinghorizons Compat.jar` in the instance's `mods` folder.
3. Launch the game. The addon creates `config/ntm_solar_alignment.properties` on first use.

## Configuration

File: `config/ntm_solar_alignment.properties`

| Property | Default | Description |
|---|---:|---|
| `enabled` | `true` | Enables the addon. |
| `space.disableGlare` | `true` | Disables Sun Glare in Orbit/Space. |
| `space.disableRays` | `true` | Disables Sun Rays in Orbit/Space. |
| `space.disableLightShafts` | `true` | Disables Light Shafts in Orbit/Space. |
| `space.nameTokens` | `space,orbit` | Provider/dimension-name tokens used as a fallback for Space detection. |
| `space.dimensionIds` | empty | Optional comma-separated dimension IDs treated as Space. |

Per-body tilt overrides are available in degrees. Leave a value empty to use NTM's `CelestialBody.axialTilt` value.
