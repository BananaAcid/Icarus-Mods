# SpeederAce_fix

> [!IMPORTANT]
> **Requires CrystalFerrai's Mod Manager or IMC (`icarus-mod-cli`).** This is a `.patch.zip` patch-set container, not a `.pak`/`.EXMODZ` drop-in, and only works with those two tools.
>
> - **CrystalFerrai's Mod Manager:** import/enable `SpeederAce_fix.patch.zip` directly as a mod zip (`mod.info` + the `.patch` document); no `.pak` merge step is needed - the manager applies the patch to the current game data.
> - **icarus-mod-cli (IMC):** extract the archive and pass the folder as a mod operand: `imc "path\to\SpeederAce_fix" --out pack.pak --deploy` (or list it alongside other mods in a merge; IMC reads the CrystalFerrai patch folder directly).

Doubles the default speed of the **Prototype Hoverframe Speeder**, based on [Nexus mod 237](https://www.nexusmods.com/icarus/mods/237).

- Mod file: `SpeederAce_fix.patch.zip`
- Version: `1.01+1`
- Original mod / authors: **IMC, NenabyTesla, ZmallBang**
- Content week: `All`
- Requires: Icarus base game only (no other mods)

## Compatibility and portability

- **Built to last:** converted to be usable longer without an author needing to update it weekly. It patches the current game data at load time instead of shipping a frozen copy of the old tables.
- **Precise patching:** patches more precisely only what needs changing, without touching anything else or causing errors.
- **Supported tools:** only works with CrystalFerrai's Mod Manager and IMC (`icarus-mod-cli`).
- **Content:** contains no baked data and is patch code only - `mod.info`, one `.patch` document and an info-only `SpeederAce_fix.EXMOD`.

## What it changes

| Change | Table | Row |
| --- | --- | --- |
| Sets the `BaseMovementSpeed_+` entry (`/Base/(Value="BaseMovementSpeed_+")`) to `500`, doubling the speeder's base movement speed | `AI/D_AIGrowth.json` | `Mount_SpeederBike` |

Every operation is a top-level `replace` on that single field; nothing else is touched.

## Installation

### CrystalFerrai's Mod Manager

Import/enable `SpeederAce_fix.patch.zip` as a mod zip (it contains `mod.info` plus the `.patch` document). No `.pak` merge step is needed; the manager applies the patch to the current game data.

### icarus-mod-cli (IMC)

Extract the archive and pass the folder as a mod operand:

```text
imc "path\to\SpeederAce_fix" --out pack.pak --deploy
```

or list it alongside other mods in a merge. IMC reads the CrystalFerrai patch folder directly.

## In-game result

- The **Prototype Hoverframe Speeder** moves at twice its default base speed.
- All other creatures, mounts, pets and stats are unchanged.

## Notes

- Works on every content week (`All`).
- Contains no payload assets and replaces no game files.
- If another mod also edits `Mount_SpeederBike` in `D_AIGrowth`, place this mod after it so the speed value wins.
