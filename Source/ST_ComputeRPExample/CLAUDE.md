# CLAUDE.md — ST_ComputeRPExample (module)

**The "modern" pattern — reference implementation for new compute work in this plugin.** Depends on `ST_ComputeCore` (see its `CLAUDE.md` for `AST_ComputeActorBase`/`UST_RPCSManager`/`FST_PingPongBuffer`).

`FST_GraphBullder_Boids` (`GraphBuilder/ST_BoidsGB`, note the typo is in the real symbol name) has static `_RenderThread` functions — `InitBoidsExample_RenderThread`, `ExecuteBoidsExample_RenderThread`, `ExecuteBoidsReadbackExample_RenderThread`, `GetBoidsExample_RenderThread` — called directly from an actor's `ExecuteComputeShader_RenderThread` override. Init uploads the initial `TArray<FST_BoidItem>` CPU-side into two RDG structured buffers (read+write), runs an init compute shader (`ST_BoidsRPCS.h`, `FST_BoidsRPInitExampleCS`), and extracts the result into the ping-pong buffer's pooled read slot. Each subsequent frame's Execute re-registers the ping-pong buffer into the current graph, dispatches the update compute shader (`FST_BoidsRPUpdateExampleCS`) reading `boidsIn`/writing `boidsOut` with a dispatch of `NumBoids / 512` groups, and re-extracts. Init and Execute end with `FST_PingPongBuffer::QueueExtractionAndSwap`: the buffer just written is extracted into `ReadPooled` and the buffer just read becomes `WritePooled`, so the two physical buffers alternate each frame and a pass never reads and writes the same one.

Two actor types consume the simulation:
- `AST_ComputeRPEmitter` feeds `UST_NiagaraDataInterfaceBoidsExampleBuffer::SetData()` directly (Structured Buffer → Niagara).
- `AST_ComputeRPDrawer` instead renders the boids buffer into a `UTextureRenderTarget2D` via a pixel/vertex shader pair (`ST_BoidsDrawerGB`/`PS`/`VS`) and feeds a material through an MID parameter (Structured Buffer → Render Target → Niagara/Material) — look here for the render-target-write RDG pattern rather than the compute-only one.

`ExecuteBoidsReadbackExample_RenderThread` demonstrates a GPU→CPU readback via `AddReadbackBufferPass`/`FRHIGPUBufferReadback` if you need to pull compute results back to the game thread.
