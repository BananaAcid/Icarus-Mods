# NoTechTreeRequirements

> [!IMPORTANT]
> **Requires CrystalFerrai's Mod Manager or IMC (`icarus-mod-cli`).** This is a `.patch.zip` patch-set container, not a `.pak`/`.EXMODZ` drop-in, and only works with those two tools.
>
> - **CrystalFerrai's Mod Manager:** import/enable `NoTechTreeRequirements.patch.zip` directly as a mod zip (`mod.info` + the `.patch` documents); no `.pak` merge step is needed - the manager applies the patches to the current game data.
> - **icarus-mod-cli (IMC):** extract the archive and pass the folder as a mod operand: `imc "path\to\NoTechTreeRequirements" --out pack.pak --deploy` (or list it alongside other mods in a merge; IMC reads the CrystalFerrai patch folder directly).

Removes level and mission requirements from the Tech Tree, allowing you to unlock any technology immediately.

- Mod file: `NoTechTreeRequirements.patch.zip`
- Version: `1.0+1`
- Original mod / author: **NoTechTreeRequirements** by **blackleet**
- Content week: `All`
- Requires: Icarus base game only (no other mods)

## Compatibility and portability

- **Built to last:** converted to be usable longer without an author needing to update it weekly. It patches the current game data at load time instead of shipping a frozen copy of the old tables.
- **Precise patching:** patches more precisely only what needs changing, without touching anything else or causing errors.
- **Supported tools:** only works with CrystalFerrai's Mod Manager and IMC (`icarus-mod-cli`).
- **Content:** contains no baked data and is patch code only - `mod.info`, two `.patch` documents and an info-only `NoTechTreeRequirements.EXMOD`.

## What it changes

| Change | Table | Rows |
| --- | --- | --- |
| Sets `/RequiredLevel` to `0` on 109 rows and `/RequiredFlags` to `[]` on 87 rows (196 operations) | `Talents/D_Talents.json` | 186 |
| Sets `/RequiredLevel` to `0` on `Blueprint_Crafting`, `Blueprint_Machine`, `Blueprint_Fabricator` and `Blueprint_Tier5_Manufacturer` | `Talents/D_TalentArchetypes.json` | 4 |

Every operation is a top-level `replace` on exactly those fields; nothing else is touched.

Deliberately **not** included from the old bake:

- `/Position` talent-tree rearrangements (145 nodes moved) and the 91 rows that only carried a Position change. The tree keeps the current game layout - the requirements are gone anyway.
- The `/Description` edit.

## Installation

### CrystalFerrai's Mod Manager

Import/enable `NoTechTreeRequirements.patch.zip` as a mod zip (it contains `mod.info` plus the `.patch` documents). No `.pak` merge step is needed; the manager applies the patches to the current game data.

### icarus-mod-cli (IMC)

Extract the archive and pass the folder as a mod operand:

```text
imc "path\to\NoTechTreeRequirements" --out pack.pak --deploy
```

or list it alongside other mods in a merge. IMC reads the CrystalFerrai patch folder directly.

## In-game result

- Technology nodes in the Tech Tree have no level or mission requirement, so any technology can be unlocked immediately.
- The talent-tree layout stays exactly as the current game version ships it.

## Notes

- Works on every content week (`All`).
- This is a forward patch: it keeps base-game rows and fields the old mod bake did not know about.
- Contains no payload assets and replaces no game files.
