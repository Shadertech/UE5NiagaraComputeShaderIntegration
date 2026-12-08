# CLAUDE.md — ST_ComputeRPSUBExample (module)

Extends `ST_ComputeRPExample`'s pattern (see its `CLAUDE.md`) one step further: compute output → the material scene uniform buffer, instead of → Niagara or a render target.

`FST_SceneUBtoMatSceneViewExtension` (`SceneView/`) is an `FSceneViewExtensionBase` registered as a global scene view extension. Each frame, `SetupViewFamily`/`PreRenderViewFamily_RenderThread` copy the actor-set boids buffer (`SetBoidsData`, game-thread) into a render-thread-local copy, register it as an SRV, and `Set()` it into the engine's `FSceneUniformBuffer` under a custom `SceneUB::ComputeExample` slot (falling back to `GSystemTextures.GetDefaultStructuredBuffer` when no data is bound yet, so materials never bind a null SRV).

`ST_BoidsSamplerExpression` is the material-expression-side counterpart that reads this scene UB slot from HLSL.

**This is the only module in the plugin that touches the global scene uniform buffer** — changes to the scene UB layout must stay in sync between this view extension and the expression's HLSL. (For comparison, `ST_VJMaster`'s `ST_AudioVisualisation` module does the equivalent scene-UB-injection trick for audio analysis data instead of a boids buffer — same `FSceneViewExtension` pattern, different payload.)
