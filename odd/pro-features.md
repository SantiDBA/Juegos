# Pro Features Implementation

Objective: Enhance Rovotower with new difficulty, balance, gameplay mechanics, UI improvements, and performance optimizations for the next pro version.

Branch: `feature/robotower-pro`

Delivery Strategy: ask-on-risk (default), work-unit commits.

Test Runner: `npm run typecheck` + `npm run build` (no test framework configured; test-first exception documented in Log).

## Specs

S1: Add a new difficulty level "Extreme" that increases enemy health by 50%, speed by 25%, and reduces stars earned by 50%.

S2: Rebalance tower costs and damages:
   - Increase Lanza cost from 60 to 75.
   - Decrease Freno cost from 30 to 25.
   - Increase Bobina damage from 20 to 25.
   - Adjust Blaster damage from 7 to 9.

S3: Add two new enemy types:
   - Tank: 2x base health, 0.7x speed, immune to shielded damage.
   - Rápido: 0.7x base health, 1.8x speed.

S4: Implement deeper upgrade system:
   - Allow towers to be upgraded to level 5.
   - Add 2 upgrade levels per tower with unique improvements (e.g., +10% damage, +15% range).

S5: Improve UI/UX:
   - Add visual range indicators when placing towers.
   - Add interest rate explanation in HUD tooltip.
   - Add "range ring" visual for each tower type.
   - Add better feedback for tower placement errors.

S6: Add new game modes:
   - "Desafío" mode: survive 12 waves within a time limit.
   - "Sobrevivencia" mode: nucleus has limited health instead of lives.

S7: Optimize performance:
   - Implement object pooling for enemies and projectiles.
   - Add LOD for distant enemies and towers.
   - Optimize rendering for low-end devices.

## Tasks

- [x] T1 (S1) Implement Extreme difficulty: `DifficultyMods` table, save/seed/UI handling, -50% star multiplier. Route: inline. Evidence: `npm run typecheck` + `npm run build` OK. Commit: 13748d1
- [x] T2 (S2) Rebalance towers: Lanza 60→75, Freno 30→25, Bobina damage 20→25, Bláster damage 7→9 (TOWER_DEFS + towerbar labels). Route: inline. Evidence: `npm run typecheck` + `npm run build` OK. Commit: 13748d1
- [x] T3 (S3) Add Tank and Rápido enemies: EnemyKind, ENEMY_STATS table, wave patterns, spawnEnemy, tank damage rule. Route: inline. Evidence: `npm run typecheck` + `npm run build` OK. Commit: 7b50735
- [x] T4 (S4) Deeper upgrades to level 5: `MAX_TOWER_LEVEL`, level 4 +10% daño, level 5 +15% alcance, inspect hint, towerStats used by fire/updateTowers. Route: inline. Evidence: `npm run typecheck` + `npm run build` OK. Commit: 715d353
- [x] T5 (S5) Range indicators visual + range ring + placement error feedback: anillo fantasma con color de torre y rojo al bloquear, anillo persistente de la torre inspeccionada, feedback rojo + shake + toast con faltante de chatarra. Route: inline. Evidence: `npm run typecheck` + `npm run build` OK. Commit: d77cf56
- [x] T6 (S5) Interest rate explanation tooltip in HUD: `title` en el ítem interés (10%, tope 40), estilo `hud-help` y leyenda del overlay actualizada. Route: inline. Evidence: `npm run typecheck` + `npm run build` OK. Commit: d77cf56
- [x] T7 (S6) New modes "Desafío" and "Sobrevivencia": `GameMode` + `GAME_MODES`, selector en overlay, HUD de juego/dificultad/tiempo, límite de 7:00 con derrota por timeout, y núcleo con 100 de vida y daño por fuga según enemigo. Route: inline. Evidence: `npm run typecheck` + `npm run build` OK. Commit: ffa72d3
- [x] T8 (S7) Performance: enemy/projectile object pooling (`enemyPool`, `projectilePool` reusing objects/vectors/mesh), enemy LOD (far healthy enemies hide visor/HP, threshold tighter on LOW_POWER), tower LOD (no accents/level rings on LOW_POWER), shadows disabled on LOW_POWER. Route: inline. Evidence: `npm run typecheck` + `npm run build` OK. Commit: 8048e1e

## Log

L1: pido que arme la planificacion de todas las mejoras. Si se pueden agregar como tareas ODD mejor, y arrancamos la implementacion
L2 (2026-12-23): Retomada la feature en rama `feature/robotower-pro` desde `main` con la edición parcial de T1; se borró el scratch `src/main.ts.new`. `.atl/*` queda fuera de todos los commits. Sin test framework: se documenta la excepción y se verifica con `npm run typecheck` y `npm run build`. Siguiente: T1 + T2 como WU1.
L3 (2026-12-23): T1 implementado: `DifficultyMods` centraliza hp/speed/reward/starMul/label/hint; `extreme` (+50% vida, +25% velocidad, estrellas x0.5 con mínimo 1) agregado a save, seed (salt 0x85ebca6b), botón de dificultad y HUD. T2 implementado: costos y daños rebalanceados en `TOWER_DEFS` y labels del towerbar. Assumption: Extremo conserva la reducción de recompensa de Difícil (x0.9). `npm run typecheck` y `npm run build` OK.
L4 (2026-12-23): Mirror de Engram pendiente: `mem_save` falló con `unknown_session` (sesión del runtime no registrada); se sincronizó al iniciar la sesión con `mem_session_start` del proyecto `juegos`: mirror `odd/pro-features/tasks` guardado (id 605) y resumen de sesión guardado (id 606).
L5 (2026-12-23): T3 implementado: `EnemyKind` suma `tank` y `rapido`; `ENEMY_STATS` centraliza hp/speed/reward/scale/shield; patrones de oleadas introducen Rápido desde la oleada 4 y Tanque desde la 7 (jefe sigue en oleadas múltiplo de 5); `spawnEnemy` usa la tabla; `damageEnemy` aplica al Tanque x0.75 y descarta armorShred. Assumption: "immune to shielded damage" se interpreta como resistencia fija al daño de escudo/anti-blindaje (sin interacción con escudos, que el Tanque no tiene). `npm run typecheck` y `npm run build` OK.
L6 (2026-12-23): T4 implementado: `MAX_TOWER_LEVEL = 5`; `towerStats` aplica +10% daño desde nivel 4 y +15% alcance en nivel 5; panel de inspección muestra `nivel X/5` y el próximo perk; `fire`, `updateTowers` y Freno ahora consumen `towerStats` en vez de fórmulas duplicadas; texto de ayuda actualizado a nivel 5. `npm run typecheck` y `npm run build` OK.
L7 (2026-12-23): T5 implementado: `rangeRing` persistente para la torre inspeccionada (color de la torre, radio `towerStats().range`, se actualiza al mejorar), fantasma de colocación visible también en celdas bloqueadas con `ghostRange` del color de la torre o rojo, y `rejectPlacement` con impacto/anillo rojo + shake + toast con chatarra faltante. T6 implementado: tooltip nativo vía `title` en el HUD de interés con tope 40 y leyenda actualizada. `npm run typecheck` y `npm run build` OK.
L8 (2026-12-23): T7 implementado: `GameMode` (`clasico`/`desafio`/`sobrevivencia`) con selector en overlay, HUD muestra modo de juego y dificultad por separado; Desafío corre un límite de 420 s visible como cuenta regresiva y al agotarse pierde con título «Tiempo agotado»; Sobrevivencia arranca el núcleo con 100 de vida y `reachCore` resta daño por tipo (`LEAK_DAMAGE`: grunt 8, swarm 4, armored 14, shielded 10, splitter 8, tank 20, rapido 6, boss 35), con estrellas por proporción de vida restante. Assumption: el modo es por sesión (no se persiste) y Desafío cuenta también la espera entre oleadas dentro de los 7 minutos. En móvil el HUD permite wrap. `npm run typecheck` y `npm run build` OK.
L9 (2026-12-23): T8 implementado: pools de objetos para enemigos (`enemyPool` reutiliza objeto, `pos`, `mesh` y campos) y proyectiles (`projectilePool` reutiliza objeto, `aim`, `pos`), devueltos en `removeEnemy`, `updateProjectiles` y `clearEntities`; LOD de enemigos por distancia al núcleo (lejanos y sanos ocultan visor/barras, umbral 12 normal y 8 en LOW_POWER; jefes y heridos siempre detallados); LOD de torres en LOW_POWER (sin acento ni anillos de nivel); `USE_SHADOWS = !LOW_POWER` apaga shadow map y `sun.castShadow` en equipos lentos, sumado a SSAO off, bloom reducido, pixel budget 1.2M y rocas reducidas ya existentes. `npm run typecheck` y `npm run build` OK. Todos los tasks T1–T8 completos.
