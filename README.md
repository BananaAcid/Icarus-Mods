# Icarus-Mods

Some Icarus game mods and mod fixes by **BananaAcid**. 

> [!IMPORTANT]
> **The `.patch.zip` entries only work with CrystalFerrai's Mod Manager or IMC (`icarus-mod-cli`).**
> Import `*.patch.zip` directly as a mod zip in CrystalFerrai's Mod Manager, or extract it and pass the folder to IMC as a mod operand (`imc "<folder>" --out pack.pak --deploy`). They are patch-set containers, not `.pak`/`.EXMODZ` drop-ins.

The newer `.patch.zip` entries are CrystalFerrai patch-set containers. They contain no baked data and patch only what needs changing, so they keep working across game weeks without weekly updates.

## Available mods

| Mod | Version | Week | Requires | Download |
| --- | --- | --- | --- | --- |
| Agents_Hidden_Things_fix | 1.0+1 | All | Agents_Hidden_Things, Extended_Wire_and_Pipe_Tool (apply after both) | [Agents_Hidden_Things_fix.patch.zip](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/Agents_Hidden_Things_fix.patch.zip) |
| SalJam_SuperTeslaCoil_fix | 1.3 | All | SalJam_SuperTeslaCoil | [SalJam_SuperTeslaCoil_fix.EXMODZ](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/SalJam_SuperTeslaCoil_fix.EXMODZ) |
| SalJam_Workshop_Deployables_fix | 1.1 | 243-260 (deprecated) | SalJam_Workshop_Deployables | [SalJam_Workshop_Deployables_fix.EXMODZ](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/SalJam_Workshop_Deployables_fix.EXMODZ) |
| SalJam_Repair_Bench_fix | 1.1 | 243-260 (deprecated) | SalJam_Repair_Bench | [SalJam_Repair_Bench_fix.EXMODZ](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/SalJam_Repair_Bench_fix.EXMODZ) |
| NoTechTreeRequirements | 1.0+1 | All | - | [NoTechTreeRequirements.patch.zip](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/NoTechTreeRequirements.patch.zip) |
| olympus_ore_overhaul | 1.1+1 | All | - | [olympus_ore_overhaul.patch.zip](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/olympus_ore_overhaul.patch.zip) |
| SpeederAce_fix | 1.01+1 | All | - | [SpeederAce_fix.patch.zip](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/SpeederAce_fix.patch.zip) |
| TrueProgression_LevelCap313 | 1.0+1 | All | - | [TrueProgression_LevelCap313.patch.zip](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/TrueProgression_LevelCap313.patch.zip) |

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
| Adds the `Tesla_Coil_ADV` talent node in the **T5 Manufacturer** tree, one row above the vanilla `Tesla_Coil` node (X 7900 / Y 100), requiring `Tesla_Coil` | `D_Talents` | `Tesla_Coil_ADV` |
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

## NoTechTreeRequirements

> [!IMPORTANT]
> **Requires CrystalFerrai's Mod Manager or IMC (`icarus-mod-cli`).** `NoTechTreeRequirements.patch.zip` is a `.patch.zip` patch-set container, not a `.pak`/`.EXMODZ` drop-in, and only works with those two tools. Import it directly as a mod zip in CrystalFerrai's Mod Manager, or extract it and pass the folder to IMC as a mod operand (`imc "<folder>" --out pack.pak --deploy`).

Removes level and mission requirements from the Tech Tree (original mod by **blackleet**), so any technology can be unlocked immediately. Patches are CrystalFerrai patch-set files only (no baked data): `/RequiredLevel` -> `0` and `/RequiredFlags` -> `[]` on `D_Talents` (186 rows) and `/RequiredLevel` -> `0` on 4 `D_TalentArchetypes` rows. The old mod's tree-layout `/Position` moves and `/Description` edit are deliberately not shipped.

Full description and installation notes: [NoTechTreeRequirements.readme.md](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/NoTechTreeRequirements.readme.md)

### What it changes

| Change | Table | Rows |
| --- | --- | --- |
| `/RequiredLevel` -> `0` and `/RequiredFlags` -> `[]` | `D_Talents` | 186 |
| `/RequiredLevel` -> `0` | `D_TalentArchetypes` | 4 |

### Install

1. In **CrystalFerrai's Mod Manager**, import/enable `NoTechTreeRequirements.patch.zip`; or with IMC extract it and pass the folder as a mod operand (`imc "<folder>" --out pack.pak --deploy`).
2. Works on every content week (`All`); no other mods required.

## olympus_ore_overhaul (Lithium Uranium on Olympus)

> [!IMPORTANT]
> **Requires CrystalFerrai's Mod Manager or IMC (`icarus-mod-cli`).** `olympus_ore_overhaul.patch.zip` is a `.patch.zip` patch-set container, not a `.pak`/`.EXMODZ` drop-in, and only works with those two tools. Import it directly as a mod zip in CrystalFerrai's Mod Manager, or extract it and pass the folder to IMC as a mod operand (`imc "<folder>" --out pack.pak --deploy`).

Adds lithium, ruby and uranium to Olympus caves (original mod by **IMC/TangoSixNine**). Patch-set container only (no baked data): adds ore voxel entries to the Arctic, Desert and Conifer cave regions and repoints the existing `Metal_Dense` voxel's `/ResourceType/RowName` to `Uranium_Raw`; normal iron is untouched.

Full description and installation notes: [olympus_ore_overhaul.readme.md](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/olympus_ore_overhaul.readme.md)

### What it changes

| Change | Table | Rows |
| --- | --- | --- |
| Adds `Metal_Dense`, `Lithium_Ore_Dense` and `Ruby_Ore_Dense` voxel entries to `Arctic_Caves_1`, `Desert_Caves_1` and `Conifer_Caves_1` | `D_VoxelDistributionRegion` | 3 |
| Sets `Metal_Dense` `/ResourceType/RowName` to `Uranium_Raw` | `D_VoxelSetupData` | 1 |

### Install

1. In **CrystalFerrai's Mod Manager**, import/enable `olympus_ore_overhaul.patch.zip`; or with IMC extract it and pass the folder as a mod operand (`imc "<folder>" --out pack.pak --deploy`).
2. Works on every content week (`All`); no other mods required.

## SpeederAce_fix

> [!IMPORTANT]
> **Requires CrystalFerrai's Mod Manager or IMC (`icarus-mod-cli`).** `SpeederAce_fix.patch.zip` is a `.patch.zip` patch-set container, not a `.pak`/`.EXMODZ` drop-in, and only works with those two tools. Import it directly as a mod zip in CrystalFerrai's Mod Manager, or extract it and pass the folder to IMC as a mod operand (`imc "<folder>" --out pack.pak --deploy`).

Doubles the default speed of the **Prototype Hoverframe Speeder** (original mod by **IMC, NenabyTesla, ZmallBang**, based on [Nexus mod 237](https://www.nexusmods.com/icarus/mods/237)). Patch-set container only (no baked data): sets `BaseMovementSpeed_+` to `500` on `Mount_SpeederBike` in `D_AIGrowth`.

Full description and installation notes: [SpeederAce_fix.readme.md](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/SpeederAce_fix.readme.md)

### What it changes

| Change | Table | Row |
| --- | --- | --- |
| Sets `BaseMovementSpeed_+` to `500` | `D_AIGrowth` | `Mount_SpeederBike` |

### Install

1. In **CrystalFerrai's Mod Manager**, import/enable `SpeederAce_fix.patch.zip`; or with IMC extract it and pass the folder as a mod operand (`imc "<folder>" --out pack.pak --deploy`).
2. Apply after any other mod that edits `Mount_SpeederBike`. Works on every content week (`All`).

## TrueProgression_LevelCap313

> [!IMPORTANT]
> **Requires CrystalFerrai's Mod Manager or IMC (`icarus-mod-cli`).** `TrueProgression_LevelCap313.patch.zip` is a `.patch.zip` patch-set container (table `.patch` + payload growth-curve assets), not a `.pak`/`.EXMODZ` drop-in, and only works with those two tools. Import it directly as a mod zip in CrystalFerrai's Mod Manager, or extract it and pass the folder to IMC as a mod operand (`imc "<folder>" --out pack.pak --deploy`).

Raises the level cap to 313 with continued XP scaling after 60, grants missed talent/solo points to characters already above the vanilla max, and raises mount/pet caps to 82 (original mod by **Deviol**). Patch-set container: one table `.patch` (no baked table data) plus the 8 cooked growth-curve asset pairs the base game does not ship.

Full description and installation notes: [TrueProgression_LevelCap313.readme.md](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/TrueProgression_LevelCap313.readme.md)

### What it changes

| Change | Table | Row |
| --- | --- | --- |
| `/MaxDisplayLevel` and `/MaxLevel` -> `313` | `D_CharacterGrowth` | `Player` |
| Adds `/MaxDisplayLevel` and `/MaxLevel` = `82` | `D_CharacterGrowth` | `AI_Mounts` |
| `/MaxDisplayLevel` and `/MaxLevel` -> `82` | `D_CharacterGrowth` | `AI_Pets` |

### Install

1. In **CrystalFerrai's Mod Manager**, import/enable `TrueProgression_LevelCap313.patch.zip`; or with IMC extract it and pass the folder as a mod operand (`imc "<folder>" --out pack.pak --deploy`).
2. Works on every content week (`All`); no other mods required.

## Agents_Hidden_Things_fix

> [!IMPORTANT]
> **Requires CrystalFerrai's Mod Manager or IMC (`icarus-mod-cli`).** `Agents_Hidden_Things_fix.patch.zip` is a `.patch.zip` patch-set container, not a `.pak`/`.EXMODZ` drop-in, and only works with those two tools. Import it directly as a mod zip in CrystalFerrai's Mod Manager, or extract it and pass the folder to IMC as a mod operand (`imc "<folder>" --out pack.pak --deploy`).

Removes the two unfinished road-placement tools that ship with **Agent's Hidden Things** and **Extended Wire and Pipe Tool**: the **Road Kit recipe** and the **Path Creator Kit** (the Orbital Exchange item from Agent's Hidden Things). Both are unreliable in game - placed paths can lack a solid mesh and placed paths can suddenly stop being removable - so this add-on takes them out while leaving the rest of both mods unchanged (original mods by **AgentKush**).

Full description and installation notes: [Agents_Hidden_Things_fix.readme.md](https://raw.githubusercontent.com/BananaAcid/Icarus-Mods/main/Agents_Hidden_Things_fix.readme.md)

### What it changes

| Change | Table | Row |
| --- | --- | --- |
| Removes the Road Kit crafting recipe (Machining Bench / Fabricator / Manufacturer) | `Crafting/D_ProcessorRecipes.json` | `Kit_Road` |
| Removes the Path Creator Kit from the Orbital Exchange | `MetaWorkshop/D_WorkshopItems.json` | `Meta_Agent_Hidden_Settlement_Path_Placer` |
| Removes the Path Creator Kit's talent-tree node | `Talents/D_Talents.json` | `Talent_Agent_Hidden_Settlement_Path_Placer` |
| Removes the Path Creator Kit item row | `Items/D_ItemsStatic.json` | `Agent_Hidden_Settlement_Path_Placer` |
| Removes the Path Creator Kit item template row | `Items/D_ItemTemplate.json` | `Agent_Hidden_Settlement_Path_Placer` |
| Removes the Path Creator Kit consumable trait | `Traits/D_Consumable.json` | `Agent_Hidden_Settlement_Path_Placer` |
| Removes the Path Creator Kit display name, icon and description | `Traits/D_Itemable.json` | `Item_Agent_Hidden_Settlement_Path_Placer` |

### Install

1. Install/enable **Agents_Hidden_Things** and **Extended_Wire_and_Pipe_Tool** first.
2. Import/enable `Agents_Hidden_Things_fix.patch.zip` (CrystalFerrai's Mod Manager), or with IMC extract it and pass the folder as a mod operand.
3. **Apply the fix AFTER Agents_Hidden_Things and Extended_Wire_and_Pipe_Tool** so its `remove` operations run last.
4. Works on every content week (`All`); the `remove` operations are no-ops when the rows are absent.

## License

See [LICENSE](LICENSE).
