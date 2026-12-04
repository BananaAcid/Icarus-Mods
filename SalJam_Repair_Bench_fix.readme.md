# SalJam_Repair_Bench_fix

> [!CAUTION]
> **DEPRECATED - only for week 243 to week 260.** SalJam fixed the base mod upstream
> (2026-12-03, week 261); update `SalJam_Repair_Bench` and remove this fix.
> Resolved in [SalJam55/IcarusMods#4](https://github.com/SalJam55/IcarusMods/issues/4).

Keeps **SalJam_Repair_Bench** (the Speedy Advanced Alteration Bench) from crashing the game/server on Icarus builds of weeks 243-260.

- Mod file: `SalJam_Repair_Bench_fix.EXMODZ`
- Version: `1.1`
- Author: BananaAcid (fix only - the mod itself is by **SalJam**)
- Content week: `All` (only needed for weeks 243-260)
- Required base mod: **SalJam_Repair_Bench** (by SalJam); the EXMOD declares
  `"dependencies": ["SalJam_Repair_Bench"]`, so `imc` checks the merge order for you
- Apply **after** the base mod

## What it fixes

Current Icarus builds removed the recipe-proxy subsystem (`BPC_Recipe_Proxy` and the `ProxyMesh*` functions on `BP_DeployableBase`). The Speedy Advanced Alteration Bench blueprint still hard-imports it:

| Blueprint | What happens |
| --- | --- |
| `BP_AdvancedAlterationBenchTime` (the Advanced Alteration Bench "Time" deployable) | `BPC_Recipe_Proxy` cannot be loaded, so the blueprint class fails to initialize and placing the bench aborts the session with `Failed to find function ProxyMeshInventoryCheck` / a missing `BPC_Recipe_Proxy_C`. |

The payload (blueprint file) cannot be repaired from data alone, so this fix **repoints the deployable row** at the vanilla blueprint the broken one was already derived from:

| Change | Table | Row |
| --- | --- | --- |
| Deployable blueprint -> vanilla `BP_AdvancedAlterationBench` | `D_DeployableSetup` | `Advanced_Alteration_Bench_Time` |

Nothing else is touched. The `Time_Repair_Bench` (the repair bench itself) is **not** changed: its blueprint is a self-contained processor blueprint with no recipe-proxy dependency and loads fine on current builds.

## Installation

### Icarus Mod Manager (IMM)

1. Install and enable **SalJam_Repair_Bench**.
2. Import/enable **SalJam_Repair_Bench_fix**.
3. **Apply the fix AFTER SalJam_Repair_Bench** so the repointed deployable row wins.

### icarus-mod-cli / manual packing

List the fix **after** the base mod (merge order = input order, later mods win per field):

```text
imc SalJam_Repair_Bench SalJam_Repair_Bench_fix --out <pack.pak> --deploy
```

or put the fix on the line **below** the base mod in a `--modlist` file. Because the fix declares its
dependency, `imc` reports a `need reorder` error if the order is wrong; `--force-reorder` sorts it
automatically.

## In-game result

- The **Advanced Alteration Bench (Time)** can be placed and used again; it works as the vanilla Advanced Alteration Bench (removing attachments), which is exactly the class the broken blueprint inherited from.
- The repair side of the mod (the Time Repair Bench, electricity-only repairs over time) is untouched and keeps working as before.

## Caveats

- The replacement is the **vanilla** Advanced Alteration Bench blueprint. The mod's recipe set, electronics cost, item and icon stay as shipped, but anything that existed only in the deleted proxy component (the preview meshes shown while items are queued) is gone.
- The unused broken blueprint file still ships inside the base mod. It is no longer referenced by the deployable table, so it is never loaded.

## Notes

- The fix is a delta-only `.EXMODZ` (no payload assets); it does not replace any of SalJam's files.
- Week `All`: works on every content week.
- Only the one deployable row is repointed - removing this fix restores the original (crashing) setup.
- The diluter fix for **SalJam_Workshop_Deployables** is a different mod: `SalJam_Workshop_Deployables_fix`.
