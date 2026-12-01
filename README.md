# Icarus-Mods

Some Icarus game mods and mod fixes by **BananaAcid**.

## Available mods

| Mod | Version | Week | Requires | Download |
| --- | --- | --- | --- | --- |
| SalJam_SuperTeslaCoil_fix | 1.0 | All | SalJam_SuperTeslaCoil | [SalJam_SuperTeslaCoil_fix.EXMODZ](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/SalJam_SuperTeslaCoil_fix.EXMODZ) |

Mod index for tools (IMM / icarus-mod-cli): [modinfo.json](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/modinfo.json)

---

## SalJam_SuperTeslaCoil_fix

Restores the missing **ADV Tesla** talent-tree node for **SalJam_SuperTeslaCoil** (by SalJam) and makes that node the crafting requirement of the Super Tesla Coil.

Full description and installation notes: [SalJam_SuperTeslaCoil_fix.readme.md](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/SalJam_SuperTeslaCoil_fix.readme.md)

> [!IMPORTANT]
> SalJam_SuperTeslaCoil_fix **REQUIRES** `SalJam_SuperTeslaCoil` (the original) to be merged *FIRST*

### What it changes

| Change | Table | Row |
| --- | --- | --- |
| Adds the `Tesla_Coil_ADV` talent node in the **T5 Manufacturer** tree, one row above the vanilla `Tesla_Coil` node (X 7700 / Y 100), requiring `Tesla_Coil` | `D_Talents` | `Tesla_Coil_ADV` |
| Switches the Super Tesla Coil recipe's `Requirement` from `Tesla_Coil` to `Tesla_Coil_ADV` | `D_ProcessorRecipes` | `Telsa_Coil_ADV` |

### Install

1. Install/enable **SalJam_SuperTeslaCoil** first.
2. Enable **SalJam_SuperTeslaCoil_fix**.
3. **Apply the fix AFTER SalJam_SuperTeslaCoil** (IMM import order, or place it after the base mod in an icarus-mod-cli pack).

The fix is delta-only (no payload assets) and works on every content week (`All`).

## License

See [LICENSE](LICENSE).
