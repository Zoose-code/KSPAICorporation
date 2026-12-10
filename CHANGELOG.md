# Changelog

## 1.0.0 — first public release (KSP 1.12.x)

### Company and datacentres
- Found an AI company (name, colour, logo) from a toolbar button available in every scene.
- 20 new parts in the **AI Corporation** category: tower PCs, servers and GPU racks, the Datacentre
  Controller, the Datacentre Connector and the Datacentre Cooling Unit.
- Datacentres are built from ordinary vessels: connect them from **Possible Connections**, name them,
  and every compatible computer is detected automatically. Docking, undocking, destruction and recovery
  are tracked; destroyed datacentres stay in the records as unavailable.
- Research tiers on the tech tree (works with the stock tree and Community Tech Tree), with optional
  hardware progression in Sandbox.

### Networking
- Datacentres with an enabled Datacentre Connector within range (default 150,000 km) form compute
  clusters. Kerbin + Minmus can link; interplanetary links are out of range.
- Link bandwidth falls with distance; latency follows the speed of light.
- Per-datacentre **Disable link / Enable link** control.

### AI model training
- Model designer: parameters, training tokens, architecture (Dense, Mixture of Experts, State-Space,
  Diffusion), precision (FP32 to INT4), context length, activation checkpointing and 8-bit optimiser.
- Live estimate of memory per GPU, layout, speed, time to finish and efficiency, with a plain-language
  explanation whenever a model does not fit or the hardware cannot run its precision.
- Train on one datacentre or across a whole cluster (data parallel, or pipeline when one datacentre
  cannot hold the model).
- Training progresses by game time: across scene changes, vessel switches, time warp, saving and loading.
- Pause, resume and cancel; per-job event log; permanent training history.

### Power, heat and shutdowns
- Every computer draws electric charge according to its load, on loaded and unloaded vessels.
  KSP's Infinite Electricity cheat is honoured.
- Waste heat uses KSP's thermal system on loaded vessels and an analytic model when unloaded or in
  on-rails warp. Stock radiators and the Datacentre Cooling Unit remove it; **Cooling ON/OFF** per datacentre.
- Running out of power or overheating shuts computers down and latches them off. Restarting is manual,
  and is refused while there is no power or while a computer is still too hot.
- Each shutdown event that hits an active training job costs 10% of its current progress — exactly once.
  Saving, loading and scene changes never repeat it. Disconnections and leaving range re-plan the job
  without a penalty.
- Per-computer switch on/off and a datacentre master switch.

### Finances
- Career: hardware, training data and running costs use Funds; trained models can earn licensing income.
- Sandbox and Science: unrestricted.

### Compatibility
- Requires ModuleManager, ToolbarController and ClickThroughBlocker.
- Optional ZTheme / HUDReplacer themed toolbar icon.

### Known limitations
- Solar output of unloaded vessels ignores panel orientation.
- Switching off a single computer by hand does not cost training progress; switching off the whole
  datacentre does.
- Hardware figures are approximate public numbers used for gameplay, not benchmarks. GPU and product
  names are used descriptively; this mod is not affiliated with or endorsed by their manufacturers.
