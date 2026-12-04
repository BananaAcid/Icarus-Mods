# SalJam_Workshop_Deployables_fix

> [!CAUTION]
> **DEPRECATED - only for week 243 to week 260.** SalJam fixed the base mod upstream
> (2026-12-03, week 261); update `SalJam_Workshop_Deployables` and remove this fix.
> Resolved in [SalJam55/IcarusMods#4](https://github.com/SalJam55/IcarusMods/issues/4).

Keeps **SalJam_Workshop_Deployables** (the ore Diluters) from crashing the game/server on Icarus builds of weeks 243-260.

- Mod file: `SalJam_Workshop_Deployables_fix.EXMODZ`
- Version: `1.1`
- Author: BananaAcid (fix only - the mod itself is by **SalJam**)
- Content week: `All` (only needed for weeks 243-260)
- Required base mod: **SalJam_Workshop_Deployables** (by SalJam); the EXMOD declares
  `"dependencies": ["SalJam_Workshop_Deployables"]`, so `imc` checks the merge order for you
- Apply **after** the base mod

## What it fixes

Current Icarus builds removed the recipe-proxy subsystem (`BPC_Recipe_Proxy` and the `ProxyMesh*` functions on `BP_DeployableBase`). Both diluter blueprints that `SalJam_Workshop_Deployables` ships still call into it:

| Blueprint | What happens |
| --- | --- |
| `BP_SalJam_Diluter` (the basic Diluter) | `BPC_Recipe_Proxy` cannot be loaded, the blueprint class fails to initialize, and the first diluter placement aborts the server with `Failed to find function ProxyMeshInventoryCheck in BP_SalJam_Diluter_ADV_C`. |
| `BP_SalJam_Diluter_ADV` (the T4 Diluter) | The same defect - this is the class named in the fatal error. On a dedicated server the crash ends the session. |

The payload (blueprint files) cannot be repaired from data alone, so this fix **repoints the deployable rows** at the older diluter blueprint that is still part of the mod and still loads on current builds:

| Change | Table | Row |
| --- | --- | --- |
| Deployable blueprint -> SalJam's own `BP_SalJam_DiluterOLD` | `D_DeployableSetup` | `SalJam_Diluter` |
| Deployable blueprint -> SalJam's own `BP_SalJam_DiluterOLD` | `D_DeployableSetup` | `SalJam_Diluter_ADV` |

Nothing else is touched. `BP_SalJam_DiluterOLD` ships inside `SalJam_Workshop_Deployables`, has no recipe-proxy dependency, and needs no extra download.

## Why the recipes still work

Recipe binding is data, not blueprint logic:

`Item` -> `Processing` trait -> `DefaultRecipeSet` -> `D_RecipeSets` -> `Dilute_*` rows in `D_ProcessorRecipes`.

The recipe-set handle inside the diluter blueprint only fed the proxy preview checks that no longer exist, so repointing the deployable keeps every recipe, cost and output exactly as SalJam shipped them. Item stats, inventory size (T3/T4 processor), energy/fuel wiring and the workshop/diluter traits are also untouched.

## Installation

### Icarus Mod Manager (IMM)

1. Install and enable **SalJam_Workshop_Deployables**.
2. Import/enable **SalJam_Workshop_Deployables_fix**.
3. **Apply the fix AFTER SalJam_Workshop_Deployables** so the repointed deployable rows win.

### icarus-mod-cli / manual packing

List the fix **after** the base mod (merge order = input order, later mods win per field):

```text
imc SalJam_Workshop_Deployables SalJam_Workshop_Deployables_fix --out <pack.pak> --deploy
```

or put the fix on the line **below** the base mod in a `--modlist` file. Because the fix declares its
dependency, `imc` reports a `need reorder` error if the order is wrong; `--force-reorder` sorts it
automatically.

## In-game result

- Placing, using and picking up the **Diluter** and the **T4 Diluter** no longer crashes the game or the dedicated server.
- All diluter recipes (ore doubling and the Ruby / Lithium / Exotic conversion rows) stay available with their original costs and durations.

## Caveats

- Both diluters now run SalJam's **older** diluter blueprint. The item, recipes, processing tier and inventory are unchanged, but anything that existed only in the newer diluter blueprints is not used: the proxy mesh previews (stacked item / crafting previews) are gone, and the T4 diluter looks and behaves like the basic diluter wherever the difference lived in the blueprint rather than in the data.
- The older blueprint references two SalJam materials that the current `SalJam_Workshop_Deployables` build no longer ships (`M_SalJam_Diluter`, `M_SalJam_Diluter_1_OFF`). They are soft references, so nothing crashes; parts of the machine may render with the default material.
- The unused broken blueprint files still ship inside the base mod. They are no longer referenced by the deployable table, so they are never loaded.

## Notes

- The fix is a delta-only `.EXMODZ` (no payload assets); it does not replace any of SalJam's files.
- Week `All`: works on every content week.
- Only the two diluter deployable rows are repointed - removing this fix restores the original (crashing) setup.
- `SalJam_Repair_Bench` (the Speedy Advanced Alteration Bench) is a different mod and is fixed by its own **SalJam_Repair_Bench_fix**, not by this one.
