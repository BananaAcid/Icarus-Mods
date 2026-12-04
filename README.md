# Icarus-Mods

Some Icarus game mods and mod fixes by **BananaAcid**.

## Available mods

| Mod | Version | Week | Requires | Download |
| --- | --- | --- | --- | --- |
| SalJam_SuperTeslaCoil_fix | 1.2 | All | SalJam_SuperTeslaCoil | [SalJam_SuperTeslaCoil_fix.EXMODZ](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/SalJam_SuperTeslaCoil_fix.EXMODZ) |
| SalJam_Workshop_Deployables_fix | 1.1 | 243-260 (deprecated) | SalJam_Workshop_Deployables | [SalJam_Workshop_Deployables_fix.EXMODZ](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/SalJam_Workshop_Deployables_fix.EXMODZ) |
| SalJam_Repair_Bench_fix | 1.1 | 243-260 (deprecated) | SalJam_Repair_Bench | [SalJam_Repair_Bench_fix.EXMODZ](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/SalJam_Repair_Bench_fix.EXMODZ) |

Mod index for tools (IMM / icarus-mod-cli): [modinfo.json](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/modinfo.json)

---

## SalJam_SuperTeslaCoil_fix

Restores the **ADV Tesla** talent-tree node that **SalJam_SuperTeslaCoil** (by SalJam) removed, and makes that node the crafting requirement of the Super Tesla Coil.

Full description and installation notes: [SalJam_SuperTeslaCoil_fix.readme.md](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/SalJam_SuperTeslaCoil_fix.readme.md)

> [!IMPORTANT]
> SalJam_SuperTeslaCoil_fix **REQUIRES** `SalJam_SuperTeslaCoil` (the original) to be merged *FIRST*.
> The base mod did not break: it only removed the advanced Tesla Coil talent node, and this add-on
> puts that node back.

### What it changes

| Change | Table | Row |
| --- | --- | --- |
| Adds the `Tesla_Coil_ADV` talent node in the **T5 Manufacturer** tree, one row above the vanilla `Tesla_Coil` node (X 7700 / Y 20), requiring `Tesla_Coil` | `D_Talents` | `Tesla_Coil_ADV` |
| Switches the Super Tesla Coil recipe's `Requirement` from `Tesla_Coil` to `Tesla_Coil_ADV` | `D_ProcessorRecipes` | `Telsa_Coil_ADV` |

### Install

1. Install/enable **SalJam_SuperTeslaCoil** first.
2. Enable **SalJam_SuperTeslaCoil_fix**.
3. **Apply the fix AFTER SalJam_SuperTeslaCoil** (IMM import order, or place it after the base mod in an icarus-mod-cli pack).

The fix is delta-only (no payload assets) and works on every content week (`All`).

## SalJam_Workshop_Deployables_fix

> [!CAUTION]
> **DEPRECATED - only for week 243 to week 260.**
> SalJam fixed the base mod upstream: `SalJam_Workshop_Deployables` was re-uploaded on
> 2026-12-03 (week 261). Update the base mod and remove this fix.
> Resolved in [SalJam55/IcarusMods#4](https://github.com/SalJam55/IcarusMods/issues/4).

Keeps the ore **Diluters** from **SalJam_Workshop_Deployables** (by SalJam) from crashing the game or dedicated server on Icarus builds of weeks 243-260, where the recipe-proxy subsystem (`BPC_Recipe_Proxy`) was removed.

Full description and installation notes: [SalJam_Workshop_Deployables_fix.readme.md](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/SalJam_Workshop_Deployables_fix.readme.md)

> [!IMPORTANT]
> Only for the affected `SalJam_Workshop_Deployables` builds (broke in week 243, fixed upstream
> in week 261). If used, the fix **REQUIRES** the base mod to be merged *FIRST*.

### What it changes

| Change | Table | Row |
| --- | --- | --- |
| Repoints the deployable blueprint to SalJam's own `BP_SalJam_DiluterOLD` (shipped inside `SalJam_Workshop_Deployables`) | `D_DeployableSetup` | `SalJam_Diluter` |
| Repoints the deployable blueprint to SalJam's own `BP_SalJam_DiluterOLD` | `D_DeployableSetup` | `SalJam_Diluter_ADV` |

### Install

1. Install/enable **SalJam_Workshop_Deployables** first.
2. Enable **SalJam_Workshop_Deployables_fix**.
3. **Apply the fix AFTER SalJam_Workshop_Deployables** (IMM import order, or place it after the base mod in an icarus-mod-cli pack).

The fix is delta-only (no payload assets) and was only needed for content weeks 243-260. Recipes, item stats, processing tier and inventory are unchanged; only the broken blueprint reference is replaced.

## SalJam_Repair_Bench_fix

> [!CAUTION]
> **DEPRECATED - only for week 243 to week 260.**
> SalJam fixed the base mod upstream: `SalJam_Repair_Bench` was re-uploaded on
> 2026-12-03 (week 261). Update the base mod and remove this fix.
> Resolved in [SalJam55/IcarusMods#4](https://github.com/SalJam55/IcarusMods/issues/4).

Keeps the **Speedy Advanced Alteration Bench** from **SalJam_Repair_Bench** (by SalJam) from crashing the game or dedicated server on Icarus builds of weeks 243-260, where the recipe-proxy subsystem (`BPC_Recipe_Proxy`) was removed.

Full description and installation notes: [SalJam_Repair_Bench_fix.readme.md](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/SalJam_Repair_Bench_fix.readme.md)

> [!IMPORTANT]
> Only for the affected `SalJam_Repair_Bench` builds (broke in week 243, fixed upstream
> in week 261). If used, the fix **REQUIRES** the base mod to be merged *FIRST*.

### What it changes

| Change | Table | Row |
| --- | --- | --- |
| Repoints the deployable blueprint to the vanilla `BP_AdvancedAlterationBench` it already inherited from | `D_DeployableSetup` | `Advanced_Alteration_Bench_Time` |

### Install

1. Install/enable **SalJam_Repair_Bench** first.
2. Enable **SalJam_Repair_Bench_fix**.
3. **Apply the fix AFTER SalJam_Repair_Bench** (IMM import order, or place it after the base mod in an icarus-mod-cli pack).

The fix is delta-only (no payload assets) and was only needed for content weeks 243-260. The Time Repair Bench and the mod's recipe set and electronics cost are unchanged.

## License

See [LICENSE](LICENSE).
