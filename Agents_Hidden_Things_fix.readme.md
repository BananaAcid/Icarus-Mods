# Agents_Hidden_Things_fix

> [!IMPORTANT]
> **Requires CrystalFerrai's Mod Manager or IMC (`icarus-mod-cli`).** This is a `.patch.zip` patch-set container, not a `.pak`/`.EXMODZ` drop-in, and only works with those two tools.
>
> - **CrystalFerrai's Mod Manager:** import/enable `Agents_Hidden_Things_fix.patch.zip` directly as a mod zip (`mod.info` + the `.patch` documents); no `.pak` merge step is needed - the manager applies the patches to the current game data.
> - **icarus-mod-cli (IMC):** extract the archive and pass the folder as a mod operand: `imc "path\to\Agents_Hidden_Things_fix" --out pack.pak --deploy` (or list it alongside other mods in a merge; IMC reads the CrystalFerrai patch folder directly).

Removes the two unfinished road-placement tools that ship with **Agent's Hidden Things** and **Extended Wire and Pipe Tool**: the **Road Kit recipe** and the **Path Creator Kit** (the Orbital Exchange item from Agent's Hidden Things). Both are unreliable in game - placed paths can lack a solid mesh and placed paths can suddenly stop being removable - so this add-on takes them out while leaving the rest of both mods unchanged.

- Mod file: `Agents_Hidden_Things_fix.patch.zip`
- Version: `1.0+1`
- Original mods / author: **Agents_Hidden_Things** and **Extended_Wire_and_Pipe_Tool** by **AgentKush** (fix only by BananaAcid)
- Content week: `All`
- Requires: Icarus base game; apply **AFTER** `Agents_Hidden_Things` and `Extended_Wire_and_Pipe_Tool`

## Compatibility and portability

- **Built to last:** patches the current game data at load time instead of shipping a frozen copy of old tables.
- **Precise patching:** only the seven rows listed below are removed; nothing else is touched.
- **Supported tools:** only works with CrystalFerrai's Mod Manager and IMC (`icarus-mod-cli`).
- **Content:** contains no baked data and is patch code only - `mod.info`, seven `.patch` documents and an info-only `Agents_Hidden_Things_fix.EXMOD`.

## What it changes

| Change | Table | Row |
| --- | --- | --- |
| Removes the Road Kit crafting recipe (Machining Bench / Fabricator / Manufacturer) added by Extended Wire and Pipe Tool | `Crafting/D_ProcessorRecipes.json` | `Kit_Road` |
| Removes the Path Creator Kit from the Orbital Exchange (Agent's Hidden Things workshop tab) | `MetaWorkshop/D_WorkshopItems.json` | `Meta_Agent_Hidden_Settlement_Path_Placer` |
| Removes the Path Creator Kit's talent-tree node | `Talents/D_Talents.json` | `Talent_Agent_Hidden_Settlement_Path_Placer` |
| Removes the Path Creator Kit item row | `Items/D_ItemsStatic.json` | `Agent_Hidden_Settlement_Path_Placer` |
| Removes the Path Creator Kit item template row | `Items/D_ItemTemplate.json` | `Agent_Hidden_Settlement_Path_Placer` |
| Removes the Path Creator Kit consumable trait (the "contains 1x Path Creator" use) | `Traits/D_Consumable.json` | `Agent_Hidden_Settlement_Path_Placer` |
| Removes the Path Creator Kit display name, icon and description | `Traits/D_Itemable.json` | `Item_Agent_Hidden_Settlement_Path_Placer` |

Every operation is a top-level `remove`; nothing else is touched.

## Why

Both items let you place the game's unfinished spline roads:

- **Road Kit** (recipe added by Extended Wire and Pipe Tool) - craftable at the Machining Bench, Fabricator and Manufacturer.
- **Path Creator Kit** (Orbital Exchange kit added by Agent's Hidden Things) - opens into 1x Path Creator, the game's unreleased path-placing tool.

Placed paths are not reliable: pieces can be placed without a solid mesh (you fall through / can't walk on them), and an already-placed path can suddenly refuse to be removed.

## Installation

### CrystalFerrai's Mod Manager

Import/enable `Agents_Hidden_Things_fix.patch.zip` as a mod zip (it contains `mod.info` plus the `.patch` documents). No `.pak` merge step is needed; the manager applies the patches to the current game data.

### icarus-mod-cli (IMC)

Extract the archive and pass the folder as a mod operand:

```text
imc "path\to\Agents_Hidden_Things_fix" --out pack.pak --deploy
```

or list it alongside other mods in a merge, **after** both `Agents_Hidden_Things` and `Extended_Wire_and_Pipe_Tool` (e.g. `imc Agents_Hidden_Things Extended_Wire_and_Pipe_Tool Agents_Hidden_Things_fix ...`). IMC reads the CrystalFerrai patch folder directly.

## In-game result

- The **Road Kit** can no longer be unlocked through the Water Pipe Tool blueprint or crafted at any bench.
- The **Path Creator Kit** no longer appears in the Orbital Exchange (Agent's Hidden Things workshop tab) and its talent-tree node is gone; the kit item no longer exists.
- Everything else stays as the two base mods ship it: the extended cable/pipe/road placement ranges, the Road Kit item row and its place action, the vanilla *Path Creator* item row, and all other Agent's Hidden Things items and kits.
- No placed path is deleted from existing saves; this only stops new ones from being obtained.

## Notes

- Works on every content week (`All`).
- `remove` is a no-op when the row is absent, so the fix is harmless if applied without the base mods (it just does nothing).
- The vanilla *Path Creator* item (`Settlement_Path_Placer` / `Item_Settlement_PathPlacer`) is deliberately left in place; only the two named items (Road Kit recipe and Path Creator Kit) are removed.
- Contains no payload assets and replaces no game files.
- If another mod re-adds the Road Kit recipe or the Path Creator Kit after this fix, place this mod after it so the `remove` wins.
