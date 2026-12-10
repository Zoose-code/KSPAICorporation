# KSP AI Corporation

A Kerbal Space Program 1.12.x mod: found an AI company, build real computer hardware out of KSP parts,
launch it as datacentres anywhere in the Kerbol system, network them into clusters, and design and
train AI models on them — with power, heat, shutdowns and progress penalties that matter.

## Install

Copy `GameData/KSPAICorporation` into your KSP `GameData` folder (or run `.\build.ps1 -Install`).

**Requires:** ModuleManager, ToolbarController (`001_ToolbarControl`), ClickThroughBlocker.
**Optional:** ZTheme/HUDReplacer (themed toolbar icon), CommunityTechTree (tech nodes sit at the bottom of either tree).

## Playing

1. Click the **chip toolbar button** (KSC, VAB/SPH, flight, map, tracking station) and found your company
   (name, colour, logo — any PNG in `GameData/KSPAICorporation/Logos/` or any `Flags` folder can be a logo).
2. In the VAB/SPH (category **AI Corporation**), build a vessel with a **Datacentre Controller**, some
   **tower PCs / servers**, power (batteries + solar/RTG/reactors), cooling (stock radiators or the
   **Datacentre Cooling Unit**) and optionally a **Datacentre Connector**.
3. Launch it — to orbit, or land it anywhere.
4. Open **Possible Connections**, press **Connect**, name the datacentre. It is registered with its body,
   location (Surface / Low Orbit / High Orbit) and every computer found on the vessel.
5. Datacentres with enabled connectors within range (default 150,000 km) form compute clusters.
   Kerbin + Minmus can link; interplanetary links (e.g. Kerbin–Duna) are always out of range.
6. **Models** tab → *Design a new model*: parameters, tokens, architecture (Dense / MoE / SSM / Diffusion),
   precision (FP32…INT4), context, memory savers. The live estimate shows memory per GPU, layout,
   tokens/s, ETA and *why* a model does not fit. Pick a datacentre or a whole cluster and start training.
7. Training runs in the background by game time — across scene changes, vessel switches, time warp and
   save/load. Pause/resume/cancel any time (a manual pause never costs progress).

### Power, heat and shutdowns

* Every computer draws EC by load. If a datacentre cannot be supplied, **all its computers shut down**
  and latch off. Restore power, then press **Restart all computers** (refused while there is no power).
* Waste heat goes into KSP's thermal system (loaded vessels) or an analytic model (unloaded / on-rails
  warp). A computer reaching its limit **overheats and shuts down**; restart is refused until it is
  8 K below the limit. **Cooling ON/OFF** switches every radiator on a datacentre.
* Each shutdown **event** that hits an active training job (power loss, overheat of a computer the job
  uses, switching the datacentre off, destruction/recovery) costs **10% of the job's current progress,
  once**. Save/load, scene changes and status checks never re-apply it. Disconnecting a link
  (**Networking → Disable link**) or drifting out of range is not a shutdown: the job just re-plans.
* Per-computer **Switch off / Switch on** (Hardware panel or the part's menu) and a datacentre
  **Turn OFF** master switch (asks first if training would lose 10%).

### Finances

Career: hardware, data and training cost Funds; trained models can earn licensing revenue (daily).
Sandbox/Science: unrestricted. Revenue sources implement `IRevenueSource`.

## Project layout

| Path | What |
|---|---|
| `Source/KSPAICorp/` | C# plugin (C# 7.3, compiled against KSP's own assemblies) |
| `GameData/KSPAICorporation/` | The mod as installed (plugin, parts, models, configs, icons, logos) |
| `GameData/.../Hardware/HardwareCatalogue.cfg` | **Runtime** GPU / hardware / tier specs (MM-patchable) |
| `GameData/.../Settings.cfg` | Defaults for new saves (range, power & heat scale, training, finance…) |
| `Tools/aicorp_data.py` | Single source of truth for hardware, parts and model dimensions |
| `Tools/generate_configs.py` | Generates the catalogue, part `.cfg`s and the tech-tree patch |
| `Tools/mu_format.py` | KSP `.mu` reader/writer (validated against all stock models) |
| `Blender/AICorp_Parts.blend` | Editable Blender project with every part (20, incl. the Cooling Unit) |
| `Blender/scripts/build_models.py` | Builds the models + texture atlas in Blender and exports `.mu` |
| `Blender/scripts/build_icons.py` | Toolbar icons and built-in logos |
| `build.ps1` | Compiles the plugin (VS Build Tools Roslyn), `-Install` copies to KSP |

### Rebuilding

```powershell
py -I Tools\generate_configs.py        # configs from Tools/aicorp_data.py
.\build.ps1 -Install                    # plugin
```
### Releasing

1. Bump the version in `GameData/KSPAICorporation/KSPAICorporation.version` **and**
   `Source/KSPAICorp/Properties/AssemblyInfo.cs` (the packager refuses a mismatch), add a `CHANGELOG.md` entry.
2. `.\build.ps1 -Package` → `dist\KSPAICorporation-<version>.zip` (GameData folder + README, LICENSE,
   CHANGELOG; no debug symbols). Test it on a clean KSP install with only the required mods.

Models: run `Blender/scripts/build_models.py` in Blender 5.x (Text Editor, the Blender MCP, or headless:
`blender -b --factory-startup --python <script that runpy's build_models.py>`), then re-run
`generate_configs.py` so attach nodes follow the exported bounds.

## Architecture

* `AICorpScenario` — per-save persistence, 1 s company tick (reconcile → network), 0.5 s training /
  background power / finance tick. `WorldReady` gates everything until the scene has settled.
* `CompanyState` → `DatacentreRecord`, `HardwareRecord` (part `persistentId`), `AIModelRecord`,
  `TrainingJobRecord` (persisted `contributing` datacentres + `contributingHw` computers — the basis of
  the once-per-event penalty), `TrainingHistoryRecord` (permanent).
* `TrainingSimulator` — pure maths: FLOPs, memory per GPU, roofline speed, data/pipeline parallel,
  link bandwidth/latency, efficiency. `TrainingService` — exclusive hardware allocation by start time,
  progress by UT, re-planning, penalties, completion.
* `HardwareService` — switch on/off, restart rules, power-loss / overheat trips.
* `PowerModel` / `ThermalModel` — loaded = KSP resource & thermal systems; unloaded/packed = analytic.
* `NetworkService` — distance-based links and compute clusters (union-find).
* `FinanceService`, `ResearchService`, `DatacentreService` (discovery, merge, destruction, link & cooling
  master controls).

## Licence

Copyright (C) 2026 The KSP AI Corporation authors. Code, configs, models, textures and Blender files are
released under the **GNU General Public License v3.0** (see `LICENSE`). You may share and modify them,
but distributed modified versions must stay under GPL-3.0 and include their source.

GPU and product names are used descriptively only; this mod is not affiliated with or endorsed by their
manufacturers. Required mods (ModuleManager, ToolbarController, ClickThroughBlocker) are separate projects
under their own licences and are not bundled.

## Notes

* Hardware figures are approximate public peak numbers used for gameplay — not benchmarks.
* Unloaded datacentres estimate solar/RTG/converter output (orientation is not modelled for unloaded
  vessels; loaded ones use the real panel exposure). KSP's *Infinite Electricity* cheat is honoured.
* Fixed solar panels on an uncontrolled vessel can sit edge-on to the sun and produce nothing — give
  datacentres a probe core / reaction wheel or tracking panels.
