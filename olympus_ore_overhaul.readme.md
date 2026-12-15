# Lithium Uranium on Olympus (`olympus_ore_overhaul`)

> [!IMPORTANT]
> **Requires CrystalFerrai's Mod Manager or IMC (`icarus-mod-cli`).** This is a `.patch.zip` patch-set container, not a `.pak`/`.EXMODZ` drop-in, and only works with those two tools.
>
> - **CrystalFerrai's Mod Manager:** import/enable `olympus_ore_overhaul.patch.zip` directly as a mod zip (`mod.info` + the `.patch` documents); no `.pak` merge step is needed - the manager applies the patches to the current game data.
> - **icarus-mod-cli (IMC):** extract the archive and pass the folder as a mod operand: `imc "path\to\olympus_ore_overhaul" --out pack.pak --deploy` (or list it alongside other mods in a merge; IMC reads the CrystalFerrai patch folder directly).

Adds lithium, ruby and uranium to Olympus caves. Uranium uses the existing `Metal_Dense` voxel while normal iron remains unchanged.

- Mod file: `olympus_ore_overhaul.patch.zip`
- Version: `1.1+1`
- Internal name: `olympus ore overhaul`
- Original mod / author: **Lithium Uranium on Olympus** by **IMC/TangoSixNine**
- Content week: `All`
- Requires: Icarus base game only (no other mods)

## Compatibility and portability

- **Built to last:** converted to be usable longer without an author needing to update it weekly. It patches the current game data at load time instead of shipping a frozen copy of the old tables.
- **Precise patching:** patches more precisely only what needs changing, without touching anything else or causing errors.
- **Supported tools:** only works with CrystalFerrai's Mod Manager and IMC (`icarus-mod-cli`).
- **Content:** contains no baked data and is patch code only - `mod.info`, two `.patch` documents and an info-only `olympus_ore_overhaul.EXMOD`.

## What it changes

### `World/D_VoxelDistributionRegion.json`

Adds ore voxel entries to three Olympus cave regions (only the listed entries are added):

| Cave region | Entries added |
| --- | --- |
| `Arctic_Caves_1` | `Metal_Dense` = 20, `Lithium_Ore_Dense` = 20, `Ruby_Ore_Dense` = 3 |
| `Desert_Caves_1` | `Metal_Dense` = 20, `Lithium_Ore_Dense` = 20 |
| `Conifer_Caves_1` | `Metal_Dense` = 20, `Lithium_Ore_Dense` = 20 |

All entries reference `D_VoxelSetupData`.

### `World/D_VoxelSetupData.json`

| Row | Change |
| --- | --- |
| `Metal_Dense` | Sets `/ResourceType/RowName` to `Uranium_Raw` |

Uranium reuses the existing `Metal_Dense` voxel; the normal iron voxel entry is left untouched.

## Installation

### CrystalFerrai's Mod Manager

Import/enable `olympus_ore_overhaul.patch.zip` as a mod zip (it contains `mod.info` plus the `.patch` documents). No `.pak` merge step is needed; the manager applies the patches to the current game data.

### icarus-mod-cli (IMC)

Extract the archive and pass the folder as a mod operand:

```text
imc "path\to\olympus_ore_overhaul" --out pack.pak --deploy
```

or list it alongside other mods in a merge. IMC reads the CrystalFerrai patch folder directly.

## In-game result

- Olympus Arctic caves can spawn the ore voxel entries for metal/uranium, lithium and ruby.
- Olympus Desert and Conifer caves can spawn the ore voxel entries for metal/uranium and lithium.
- The existing `Metal_Dense` voxel yields uranium (`Uranium_Raw`); normal iron is unchanged.

## Notes

- Works on every content week (`All`).
- Contains no payload assets and replaces no game files; every operation targets an existing row in the base tables.
