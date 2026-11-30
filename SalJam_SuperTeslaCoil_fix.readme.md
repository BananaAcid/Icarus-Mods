# SalJam_SuperTeslaCoil_fix

Restores the missing **ADV Tesla** talent-tree node for **SalJam_SuperTeslaCoil** and makes that node the crafting requirement of the Super Tesla Coil.

- Mod file: `SalJam_SuperTeslaCoil_fix.EXMODZ`
- Author: BananaAcid (fix only - the Super Tesla Coil mod is by **SalJam**)
- Content week: `All`
- Required base mod: **SalJam_SuperTeslaCoil** (by SalJam)

## What it fixes

`SalJam_SuperTeslaCoil` adds the Super Tesla Coil item, its deployable, its icon and a crafting recipe, but its shipped build contains **no talent-tree row**. As a result the "ADV Tesla" node is missing from the **T5 Manufacturer** tree, and the recipe was gated behind the vanilla *Tesla Coil* talent instead.

This fix adds the node back and re-gates the recipe behind it:

| Change | Table | Row |
| --- | --- | --- |
| Adds the `Tesla_Coil_ADV` talent node, one row above the vanilla `Tesla_Coil` node (T5 Manufacturer, X 7700 / Y 100), requiring `Tesla_Coil` | `D_Talents` | `Tesla_Coil_ADV` |
| Sets the Super Tesla Coil recipe's `Requirement` from `Tesla_Coil` to `Tesla_Coil_ADV` | `D_ProcessorRecipes` | `Telsa_Coil_ADV` |

Nothing else is touched. The recipe's inputs, cost, output and the item/deployable payload stay exactly as SalJam shipped them.

## Installation

### Icarus Mod Manager (IMM)

1. Install and enable **SalJam_SuperTeslaCoil** first.
2. Import/enable **SalJam_SuperTeslaCoil_fix**.
3. **Apply the fix AFTER SalJam_SuperTeslaCoil** so its recipe change wins.

### icarus-mod-cli / manual packing

List the fix **after** the base mod (merge order = input order, later mods win per field):

```text
imc SalJam_SuperTeslaCoil SalJam_SuperTeslaCoil_fix --out <pack.pak> --deploy
```

or use `--modlist` with the fix on the line **below** `SalJam_SuperTeslaCoil`.

## In-game result

- The **ADV Tesla** node appears in the **T5 Manufacturer** tree directly above the vanilla *Tesla Coil* node.
- Learning it (it requires the vanilla *Tesla Coil* talent) makes the **Super Tesla Coil** recipe craftable at the Manufacturer.
- The recipe keeps its original cost: 200000 mJ, 400 Copper Wire, 50 Plastics, 50 Electronics, 5 Powerbank, 60 Composites, 30 Ruby Shaped.

## Notes

- The fix is a delta-only `.EXMODZ` (no payload assets); it does not replace any of SalJam's files.
- Both mods must be enabled together. Applying the fix without the base mod adds no item - the recipe row it patches does not exist there.
- Week `All`: works on every content week.
