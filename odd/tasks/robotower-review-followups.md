# RoboTower Review Follow-ups — ODD feature

Objective: track the 8 non-blocking advisory findings from the approved RDD review (lineage `review-b6cc17fa51bf006a`, target `sha256:98f0f326fc471a64326920dd4cd75d4a2283d2b846972bc6615fbf7974ce287b`, revision `sha256:8c6c214f55bc6948dcf4814d923745d85ab50b0bc714a792daf2badd3463c84d`) as later work. Route: inline, one task per change. Runner: `npm run typecheck` + `npm run build`; no test framework configured.

## Specs

S1. Usuario: `"podes guardar todas las tareas como ODD? asi las seguimos mas adelante? si es asi, hace el push"`. Derivado (assumption): las tareas son los advisory findings no bloqueantes de la revisión aprobada; ninguna reabre ni exige re-revisar el candidato `380e0d3`.

S2. Readability `R2-hud-flag-drift` (SUGGESTION, informational) — `games/robotower/src/main.ts:2097-2126`: `hudFlags` caches three derived booleans but is never invalidated when the HUD is re-rendered from an external mutation, and `hudText` is keyed only by a string literal per element. The new `refreshHud()` call added in `finish` and the 10 Hz throttle in `tick()` mean a state that changes and reverts within one 100 ms window produces no visible update at all, and the `nextDisabled` cache now carries the contract that would previously have been re-derived from `phase` every frame via the now-removed direct `nextWaveBtn.disabled` assignments in `startGame`/`finish`. Extracting the derivation into one pure helper used by both the cache and the call sites would keep the single source of truth obvious.

S3. Reliability `R3-HUD-STALE-ON-FINISH` (SUGGESTION, informational) — `games/robotower/src/main.ts:1714-1715`: finish() calls refreshHud() directly, but refreshHud() is now itself rate-limited to 10 Hz inside tick(), so the end-of-run HUD state may not appear until the next tick; since the game loop keeps running this is benign, but it shows the rate limit was applied at the wrong layer (caller-side instead of throttling writes).

S4. Readability `R2-voice-leak` (SUGGESTION, informational) — `games/robotower/src/main.ts:1392-1418`: `MAX_VOICES`/`activeVoices` relies on the `osc.onended` handler to release a voice slot, but the slots are only freed when the audio context exists and the `onended` callback actually fires. Because `playTone` returns early before `activeVoices++` only when `ctx`/`audioMaster` is missing, the guard is coupled to AudioContext scheduling; if the context is suspended or the tab is backgrounded (timers/audio callbacks throttled), `activeVoices` can stay pinned at 24 and silently mute all further SFX with no reset path. Making the counter time-based (or resettable on `ensureAudio`) would make the failure mode legible rather than an invisible stuck state.

S5. Reliability `R3-AUDIO-VOICE-DISCONNECT` (WARNING, informational) — `games/robotower/src/main.ts:1411-1416`: playTone() returns early without creating an oscillator when activeVoices >= MAX_VOICES, which is fine, but the decrement relies solely on osc.onended. If the AudioContext is suspended or the oscillator is stopped before onended fires (e.g. after ctx.close() on a restart/context loss), activeVoices can leak and the voice cap would permanently mute all SFX. There is no reset path for activeVoices.

S6. Reliability `R3-PIXEL-BUDGET-RATIO-FLOOR` (SUGGESTION, informational) — `games/robotower/src/main.ts:395-400`: pixelRatioFor() clamps the scaled ratio with `Math.max(0.65, ...)`. On very large windows (e.g. 4K display) the floor may push the buffer above PIXEL_BUDGET, defeating the stated cap. Consider whether the floor is intended as an absolute minimum quality guard rather than a budget guarantee.

S7. Reliability `R3-RESIZE-SSPAO-SIZE` (WARNING, informational) — `games/robotower/src/main.ts:447-460`: The resize() rewrite removed the explicit `ssao?.setSize(w, h)` call that the baseline had. If the SSAO pass is added later via composer.addPass, it will still be resized by composer.setSize (the composer iterates passes), so removal is likely safe — but the deletion is unverified against the SSAO pass's own internal target sizing. Since composer.setSize drives pass.setSize, this is benign unless the SSAO pass overrides size independently.

S8. Reliability `R3-TELEGRAPH-KEY-ON-WAVE` (WARNING, informational) — `games/robotower/src/main.ts:2080-2087`: updateTelegraph() memoizes on `${wave}|${queue.join(',')}`. The same key is produced while the telegraph is hidden vs. a queue that happens to produce an identical key? Not reachable since 'hidden' is a distinct sentinel string. However, the memo re-shows the element only via classList when key changes; a DOM state changed externally (e.g. overlay toggling that manipulates telegraphEl) would desync. Low risk; noted for boundary awareness.

S9. Reliability `R3-WEBGL-PROBE-CONTEXT-LOSS` (SUGGESTION, informational) — `games/robotower/src/main.ts:101-110`: detectLowPower() creates two separate canvases and calls getContext('webgl2') then getContext('webgl') — the second call is on the same `document.createElement('canvas')` expression evaluated separately, so it creates a second canvas. Both contexts are leaked (the first webgl2 probe is never lost), consuming WebGL context slots before the real renderer initializes. Browser context limits (typically 16) make this minor, but the webgl2 probe context is never released.

## Tasks

- [x] T1 (S2-S3) HUD: derivar los flags/texto desde un helper puro y throttlear la escritura, no el llamador; cubrir el estado de fin de partida sin esperar el tick. Route: inline. Evidence: `npm run typecheck` + `npm run build` OK. Commit: 7d3b523
- [ ] T2 (S4-S5) Audio: hacer `activeVoices` time-based o reseteable en `ensureAudio` para que un `onended` que no llega no mute todo el SFX. Route: inline. Commit: —
- [ ] T3 (S6) Pixel budget: decidir si el piso 0.65 es guard de calidad o garantía de presupuesto y alinearlo con `PIXEL_BUDGET` en 4K. Route: inline. Commit: —
- [ ] T4 (S7) Verificar que SSAO se redimensiona vía `composer.setSize` (o restaurar `ssao?.setSize` si hiciera falta). Route: inline. Commit: —
- [ ] T5 (S8) Telegraph: memo robusto ante cambios externos de DOM en `telegraphEl`. Route: inline. Commit: —
- [ ] T6 (S9) Probe WebGL: un solo canvas y liberar el contexto webgl2 con `WEBGL_lose_context`. Route: inline. Commit: —

## Log

L1 (2026-12-22): `podes guardar todas las tareas como ODD? asi las seguimos mas adelante? si es asi, hace el push`
L2 (2026-12-22): Origen de las tareas: review aprobada lineage `review-b6cc17fa51bf006a` (target `sha256:98f0f326…`, revisión consumida `sha256:8c6c214f…`), 3 lentes con `nan/deepseek-v4-flash`, 8 advisory findings no bloqueantes (ninguno abre corrección). Feature document creado para trabajo posterior; sin cambios de código en esta tarea.
L3 (2026-12-23): T1 implementado: `deriveHud()` puro arma textos y flags (`empDisabled`, `empReady`, `nextDisabled`, `showTimer`), `applyHud()` escribe contra el DOM real sin caché `hudFlags` (re-sincroniza si el DOM cambió por fuera); el throttle de 100 ms ahora vive en `refreshHudThrottled()` usado por `tick()`, mientras que las llamadas externas (`finish`, cambios de dificultad/modo/mapa) usan `refreshHud()` inmediato. `npm run typecheck` y `npm run build` OK.
