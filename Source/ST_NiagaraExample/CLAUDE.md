# CLAUDE.md — ST_NiagaraExample (module)

**Pure Niagara, no compute shader** — the baseline comparison against the other three example modules. `AST_NiagaraBoids` runs the entire boids simulation inside the Niagara graph using the built-in Particle Attribute Reader / `NiagaraDataInterfaceArrayFloat` data interfaces instead of any custom RDG/NDI code — `SetConstantParameters`/`SetDynamicParameters` just push simulation tunables into the Niagara user parameters via `UNiagaraFunctionLibrary` every tick.

There is no `ST_ComputeCore` compute-shader machinery involved here beyond sharing the `ST_BoidsLib.h` parameter structs (this module still depends on `ST_ComputeCore` for that shared header, but doesn't use `AST_ComputeActorBase`/`UST_RPCSManager`/RDG at all) — it exists purely as the "no compute shader" performance/complexity comparison point against `ST_ComputeRPExample`/`ST_ComputeRPLegacyExample`/`ST_ComputeRPSUBExample`.
