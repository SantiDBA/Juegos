# RoboTower Gameplay — ODD feature

Objective: implement all design improvements from the critique, one phase at a time, with a journal. Branch: `feature/robotower-gameplay`. Delivery: `ask-on-risk`, work-unit commits. Runner: `npm run build` (tsc --noEmit && vite build); no test framework configured.

## Specs

S1. Usuario: `"actua como experto disenador de juegos y critica este nuevo juegos de torres"`. Derivado (assumption, no texto literal del usuario): las mejoras son las 9 brechas de la crítica — roles de torres poco profundos, ruta única, economía sin tensión, enemigos solo escalados, sin capa activa, feedback incompleto, onboarding flaco, sin meta-progresión, sin panel de stats de mejora.

S2. Usuario: `"planifica la implementacion de todas las mejoras"`. Derivado (assumption): 8 fases — F0 cimientos/refactor, F1 economía, F2 arquetipos de enemigos + telegrafía, F3 segundo mapa, F4 roles de torres + EMP, F5 feedback/juice, F6 onboarding/meta, F7 balance y cierre.

S3. Usuario: `"trabaja con ODD si lo tenes disponible manteniendo un journal. implementa todas las fases sin preguntarme, una por una, hasta terminar"`. Implementación autorizada, sin preguntas, journal en `## Log`, una fase por vez, hasta completar.

S4. Assumption: mantener Three.js + Vite + TypeScript estricto, sin dependencias nuevas; preservar el sistema de instancing/pooling y los draw calls bajos; UI en español; arte procedural sin assets externos.

S5. Assumption: `bestWave` actual se migra al nuevo esquema de guardado; ninguna fase rompe la jugabilidad existente salvo cambio pedido explícitamente.

## Tasks

- [x] T0 (S3-S4) Fase 0 cimientos: RNG determinista (`mulberry32`), tabla `WAVES` de datos y rocas estables en `main.ts`. Route: inline. Evidence: `npm run build` OK. Commit: `87f22e9` (incluye todo el trabajo previo de RoboTower).
- [x] T1 (S1-S2,S5) Fase 1 economía: venta 65%, panel de stats, bonus/interés, penalización por filtrado. Route: inline. Commit: 916629b
- [x] T2 (S1-S2,S5) Fase 2 enemigos: 5 arquetipos + telegrafía de oleadas. Route: inline. Commit: 79f50d7
- [x] T3 (S1-S2,S5) Fase 3 segundo mapa/ruta + `bestWave` por mapa. Route: inline. Commit: 6182ddf
- [x] T4 (S1-S2,S4-S5) Fase 4 roles asimétricos, dos torres nuevas y habilidad EMP. Route: inline. Commit: 458544f
- [x] T5 (S1-S2,S4-S5) Fase 5 audio procedural, números de daño, screen shake, reduced-motion. Route: inline. Commit: f62fe75
- [x] T6 (S1-S3,S5) Fase 6 onboarding guiado, dificultad/seed, estrellas, desbloqueos y migración. Route: inline. Commit: 79ec0be
- [x] T7 (S2-S5) Fase 7 balance, verificación y cierre del journal. Route: inline. Commit: a5f2e29

## Log

L1 (2026-11-26): `trabaja con ODD si lo tenes disponible manteniendo un journal. implementa todas las fases sin preguntarme, una por una, hasta terminar`
L0a (2026-11-26): `actua como experto disenador de juegos y critica este nuevo juegos de torres`
L0b (2026-11-26): `planifica la implementation de todas las mejoras`
L0c (2026-11-26): " dale, segui" — autorización previa para instanciar torres.
L0d (2026-11-26): Critica entregada: 9 brechas de diseño; verdict "prototipo con buena piel"; próximo salto = profundidad de decisión, no más render.
L0e (2026-11-26): Plan entregado: F0-F7 con acceptance criteria.
L2 (2026-11-26): Feature document creado antes del primer cambio de source; rama `feature/robotower-gameplay` creada desde `main` con el trabajo previo de RoboTower sin commitear, pendiente de incluir en el primer work-unit. `.atl/*` modificado previamente queda fuera del alcance.
L3 (2026-11-26): T0 completado. Se agregó `mulberry32` con seed fija para las rocas y la tabla `WAVES` (count/bossLast/hp/speed/reward) consumida por `beginWave` y `spawnEnemy`. No se hizo el split completo a módulos porque el archivo ya está altamente cohesionado y el churn no aportaría valor; se documenta como decisión. `npm run build` OK (solo warning preexistente de three.module >500 kB). Siguiente: T1 economía.
L4 (2026-11-26): Work-unit 1 commiteado como `87f22e9` (`feat(robotower): add game and gameplay foundations`), 2024 insertions, incluye juego completo + doc. `.atl/*` se deja fuera. Siguiente: T1 economía.
L5 (2026-11-26): T1 implementado: venta al 65%, panel de inspección con stats, interés del 10% (tope 40) sumado al bonus de oleada, penalización por filtrado escalonada, UI de compra/venta/mejora y tecla X. `npm run build` pasó.
L6 (2026-11-26): Work-unit 2 commiteado como `916629b` (`feat(robotower): add economy decisions and tower inspection`), 167 insertions, incluye index.html, style.css y main.ts. `.atl/*` y este doc quedan fuera. Siguiente: T2 arquetipos de enemigos y telegrafía.
L7 (2026-11-26): T2 implementado: 12 oleadas escritas en datos (`WAVE_PATTERNS`) con cola de arquetipos grunt/swarm/armored/shielded/splitter/boss; multiplicadores por arquetipo en `spawnEnemy`; blindado resiste 50% del bláster; escudo absorbe antes de vida; divisor suelta 2 enjambres al morir; color por arquetipo en instancias; banner `#telegraph` con composición de la próxima ola. `npm run build` pasó (robotower HTML 4.76 kB, CSS 9.64 kB, JS 51.78 kB; solo warning preexistente de three.module).
L8 (2026-11-26): Work-unit 3 commiteado como `79f50d7` (`feat(robotower): add enemy archetypes and wave telegraph`), 129 insertions/33 deletions, incluye index.html, style.css y main.ts. `.atl/*` y este doc quedan fuera. Siguiente: T3 segundo mapa/ruta y `bestWave` por mapa.
L9 (2026-11-26): T3 implementado: dos mapas (Ferric Lands 29 celdas, Fundición 45 celdas en zigzag) con estado de ruta mutable, `applyMap(id)` reconfigura instancias de piso/spawn/core/dron y récord por mapa (`robotower.bestWave` legado para ferric, `.foundry` para el nuevo); selector de mapa en el overlay con `.map-select`. `npm run build` pasó (robotower HTML 4.8 kB, CSS 10.24 kB, JS 52.97 kB; solo warning preexistente de three.module).
L10 (2026-11-26): Work-unit 4 commiteado como `6182ddf` (`feat(robotower): add second map and per-map records`), 127 insertions/24 deletions, incluye index.html, style.css y main.ts. `.atl/*` y este doc quedan fuera. Siguiente: T4 roles asimétricos, dos torres nuevas y habilidad EMP.
L11 (2026-11-26): T4 implementado: cinco torres con roles asimétricos — Bláster perfora blindaje (daño completo contra acorazados), Bobina encadena a 2 objetivos cercanos y ralentiza 2 s, Mortero aplica área y rompe armadura 3 s, Freno pulsa un campo que ralentiza y daña a todos los enemigos en rango, Lanza hace 1.8× daño contra jefes. EMP cargable con bajas (6 por bot, 30 por jefe), disparable con E o botón al 100%, daña 45 a todos los enemigos, los ralentiza 2.5 s y produce estallido visual del dron; respeta la fase de juego. Se mantuvieron 96 slots instanciados por tipo (10 draws fijos). `npm run build` pasó (robotower HTML 5.88 kB, CSS 10.85 kB, JS 55.32 kB; solo warning preexistente de three.module).
L12 (2026-11-26): Work-unit 5 commiteado como `458544f` (`feat(robotower): add asymmetric tower roles and EMP ability`), 149 insertions/11 deletions, incluye index.html, style.css y main.ts. `.atl/*` y este doc quedan fuera. Siguiente: T5 audio procedural, números de daño, screen shake y reduced-motion.
L13 (2026-11-26): T5 implementado: audio sintetizado con WebAudio sin dependencias (disparo, impacto, baja, fuga, colocar/mejorar/vender, EMP, ola, victoria/derrota), botón de silencio y tecla M; números de daño flotantes en pool de 32 con proyección 3D→pantalla, coloreados por torre y con estilo crítico para Lanza contra jefes; sacudida de cámara vía transform del canvas en fugas, morteros, bajas de jefe, EMP y final; `prefers-reduced-motion` desactiva sacudida y elevación de números. `npm run build` pasó (robotower HTML 6.12 kB, CSS 11.69 kB, JS 58.45 kB; solo warning preexistente de three.module).
L14 (2026-11-26): Work-unit 6 commiteado como `f62fe75` (`feat(robotower): add procedural audio, damage numbers and screen shake`), 217 insertions/1 deletion, incluye index.html, style.css y main.ts. `.atl/*` y este doc quedan fuera. Siguiente: T6 onboarding, dificultad, seed, estrellas/desbloqueos y migración.
L15 (2026-11-26): T6 implementado: esquema `robotower.save.v1` con migración automática de `robotower.bestWave` legado y espejo invertido para compatibilidad; dificultad normal/difícil (+35% vida, +12% velocidad, -10% chatarra) con seed determinista por mapa+modo mostrado en HUD y colas de oleada barajadas con RNG propio; estrellas por partida (3 con núcleo ≥9 y cero fugas, 2 con ≥6, 1 otherwise) guardadas como máximo por mapa; Fundición y Freno desbloquean con 1 estrella, Lanza con 3; guía de 4 pasos con opción de saltar y persistencia de `tutorialDone`. `npm run build` pasó (robotower HTML 7.25 kB, CSS 12.74 kB, JS 62.72 kB; solo warning preexistente de three.module).
L16 (2026-11-26): Work-unit 7 commiteado como `79ec0be` (`feat(robotower): add onboarding, difficulty, stars and unlocks`), 305 insertions/20 deletions, incluye index.html, style.css y main.ts. `.atl/*` y este doc quedan fuera. Siguiente: T7 balance, verificación y cierre.
L17 (2026-11-26): T7 verificado: tabla de 12 oleadas (hp normal 23→100, jefe 148→346) frente al DPS de las cinco torres (bláster 12.7, bobina 16 + cadena, mortero 13 + área, freno 7.5 en área, lanza 21.25 / 38 contra jefes, con mejoras ×2.7 al nivel 3); economía suficiente (recompensas 4→10 por bot, 45 por jefe). Se comprobó que `finish(false)` no otorga estrellas, que `refreshMapButtons` y `refreshHud` reflejan estrellas reales, y que la telegrafía usa las colas con seed.Único ajuste: ocultar `#guide` al terminar la partida para que no tape la pantalla final. `npm run build` final pasó (robotower HTML 7.25 kB, CSS 12.74 kB, JS 62.74 kB; solo warning preexistente de three.module >500 kB).
L18 (2026-11-26): Work-unit 8 commiteado como `a5f2e29` (`fix(robotower): hide tutorial banner on game over`), 1 inserción/1 eliminación en main.ts. `.atl/*` y este doc quedan fuera. Cierre: T0–T7 completos, todas las fases verificadas con build, journal cerrado. Push, PR y merge quedan a decisión del usuario.
