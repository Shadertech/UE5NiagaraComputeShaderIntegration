# CLAUDE.md

This repo (`UE5NiagaraComputeExample`) is a standalone, independently-versioned UE5 plugin demonstrating four different ways to drive Niagara/materials from a GPU compute shader, using a shared boids simulation as the running example. It is consumed by the host FunWithShaders project as a nested/pinned git checkout under `Plugins/ST_NiagaraCSIntegration`. See `README.md` for the product overview, per-module marketing description, install steps, and `M_TestLab` usage — this file covers the internals instead.

**Engine version note**: `ST_NiagaraCSIntegration.uplugin` declares `EngineVersion: 5.7.0`, matching the host project's `EngineAssociation`. Engine upgrades for this plugin happen on dedicated per-version tracking branches (e.g. `5.6.x`/`5.7.x`) merged back into `master` — check `git log`/`git branch` for current state rather than assuming it matches a prior session.

## Modules

Every module has its own `CLAUDE.md` beside its `.Build.cs` with the full breakdown:

```
ST_ComputeCore            — Source/ST_ComputeCore/CLAUDE.md            — shared foundation (RDG actor base, dispatch manager, ping-pong buffer, NDI pattern); every other module depends on this one
ST_ComputeRPExample       — Source/ST_ComputeRPExample/CLAUDE.md       — RenderGraph Builder approach, the maintained reference implementation
ST_ComputeRPLegacyExample — Source/ST_ComputeRPLegacyExample/CLAUDE.md — manual (non-RDG) compute pipeline; reference-only, not the pattern to copy
ST_ComputeRPSUBExample    — Source/ST_ComputeRPSUBExample/CLAUDE.md    — compute output into the material scene uniform buffer
ST_NiagaraExample         — Source/ST_NiagaraExample/CLAUDE.md         — pure Niagara, no compute shader (baseline comparison)
```
