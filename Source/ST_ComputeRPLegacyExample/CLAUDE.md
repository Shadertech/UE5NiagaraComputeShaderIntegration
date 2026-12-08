# CLAUDE.md — ST_ComputeRPLegacyExample (module)

**Reference-only — not the pattern to copy for new work.** Same boids simulation and NDI-facing shape as `ST_ComputeRPExample` (see its `CLAUDE.md` and `ST_ComputeCore/CLAUDE.md`), but `ST_BoidsRPLegacyCS` and `ST_NDIBoidsExampleBufferLegacy` manage RHI resources and dispatch manually instead of going through `FRDGBuilder`/`FComputeShaderUtils::AddPass`. `ST_NDIBoidsExampleBufferLegacy` also uses the older HLSL-template (`GetParameterDefinitionHLSL`/custom `.ush` template file) + per-attribute function-signature generation style for its Niagara Data Interface, rather than `ST_ComputeCore`'s modern SHADER_PARAMETER_STRUCT-based NDI pattern.

Use this module as the "what compute shader dispatch looked like before RDG / what manual resource-lifetime management costs you" reference — `ST_ComputeRPExample` is the maintained approach per the plugin's `README.md`.
