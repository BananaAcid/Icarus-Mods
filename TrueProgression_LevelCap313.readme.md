# TrueProgression_LevelCap313

> [!IMPORTANT]
> **Requires CrystalFerrai's Mod Manager or IMC (`icarus-mod-cli`).** This is a `.patch.zip` patch-set container, not a `.pak`/`.EXMODZ` drop-in, and only works with those two tools.
>
> - **CrystalFerrai's Mod Manager:** import/enable `TrueProgression_LevelCap313.patch.zip` directly as a mod zip (`mod.info` + the `.patch` document and payload files); no `.pak` merge step is needed - the manager applies the patch to the current game data and loads the payload assets.
> - **icarus-mod-cli (IMC):** extract the archive and pass the folder as a mod operand: `imc "path\to\TrueProgression_LevelCap313" --out pack.pak --deploy` (or list it alongside other mods in a merge; IMC reads the CrystalFerrai patch folder directly).

Max out talent and solo points without making it too easy. Required XP continues scaling after 60. Grants missed points to characters already above vanilla max level.

- Mod file: `TrueProgression_LevelCap313.patch.zip`
- Version: `1.0+1`
- Original mod / author: **TrueProgression_LevelCap313** by **Deviol**
- Content week: `All`
- Requires: Icarus base game only (no other mods)

## Compatibility and portability

- **Built to last:** converted to be usable longer without an author needing to update it weekly. The table change patches the current game data at load time instead of shipping frozen copies of the game tables.
- **Precise patching:** patches more precisely only what needs changing, without touching anything else or causing errors.
- **Supported tools:** only works with CrystalFerrai's Mod Manager and IMC (`icarus-mod-cli`).
- **No baked data / patch-only table change:** the table change is one small `.patch` document (`Character/D_CharacterGrowth.json`), not a baked table dump. The only extra payload is the 8 cooked growth-curve asset pairs listed below, which the base game does not ship and which the mod needs in order to raise the level cap. This is the mod's authored asset payload, not baked data.

## What it changes

### `Character/D_CharacterGrowth.json`

| Row | Change |
| --- | --- |
| `Player` | Replaces `/MaxDisplayLevel` and `/MaxLevel` with `313` |
| `AI_Mounts` | Adds `/MaxDisplayLevel` and `/MaxLevel` = `82` |
| `AI_Pets` | Replaces `/MaxDisplayLevel` and `/MaxLevel` with `82` |

### Required cooked growth-curve assets (payload)

The base game does not ship these growth-curve definitions, so the mod carries them under `data/Character/` (each as a `.uasset` + `.uexp` pair):

- `C_MountExperienceGrowth`, `C_MountTalentGrowth`
- `C_PetExperienceGrowth`, `C_PetTalentGrowth`
- `C_PlayerBlueprintGrowth`, `C_PlayerExperienceGrowth`, `C_PlayerTalentGrowth`
- `C_SoloTalentGrowth`

## Installation

### CrystalFerrai's Mod Manager

Import/enable `TrueProgression_LevelCap313.patch.zip` as a mod zip (it contains `mod.info`, the `.patch` document and the payload files). No `.pak` merge step is needed; the manager applies the patch to the current game data and loads the payload assets.

### icarus-mod-cli (IMC)

Extract the archive and pass the folder as a mod operand:

```text
imc "path\to\TrueProgression_LevelCap313" --out pack.pak --deploy
```

or list it alongside other mods in a merge. IMC reads the CrystalFerrai patch folder directly.

## In-game result

- The player level cap (display and actual) is raised to `313`; required XP keeps scaling after level `60`.
- Characters already above the vanilla max level receive the missed talent and solo points.
- Mounts and pets have their level cap raised to `82`.
- The 8 growth-curve assets let the progression curves keep working up to the new cap.

## Notes

- Works on every content week (`All`).
- The table patch targets only the three rows above; no other character, mount or pet rows are changed.
- Without the payload growth-curve assets the mod cannot raise the caps, which is why they ship alongside the patch.
