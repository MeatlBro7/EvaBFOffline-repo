# Progreso del servidor privado (actualizado 2026-12-06)

## Estado: historia, Ground Zero y Ángeles jugables
Título → cuenta nueva → (tutorial: intro + combate 1) → **HOME** → BATTLE → **Battle Stories**
→ capítulo 1 → **episodio (drama) con recompensa** → **Stage‑01 (combate) → Victoria 3★ + recompensas**.
El progreso, las gemas y los ítems se guardan en `server/data/players.json`.

| Funciona | Pendiente |
|---|---|
| Login/cuenta, ToS, bono de login (vacío), dramas (vacío) | Tutorial: se atasca en `PilotGet` (35) → por ahora se salta (tutorial=255) |
| Historia PvS: episodios, combates, misiones, recompensas | EXP / subida de nivel de unidades (curvas perdidas) |
| Reloj de juego, eventos según fecha (reloj virtual 2023‑06‑20) | Arena (`menu_arena` vacía) |
| Combate 100 % en el cliente (AUTO, CHANGE, armas del set táctico) | Edificios, amigos |
| **Ground Zero (PvE)**: eventos activos según fecha, estamina EP, 3★, recompensas, recompensa de evento completo → regalos | PvP/MPvA en tiempo real (servidor dedicado UE, no disponible) → marcados en mantenimiento |
| **Ángeles (PvA)**: raid con aliados NPC (Rei, Mari, Kaworu, Kotone, Asuka), parámetros reales del Ángel, daño acumulado del núcleo, cansancio diario de pilotos | Recompensas de ranking de PvA |
| **Caja de regalos**: lista, recibir, regalo de bienvenida (500 gemas, `WELCOME_GEMS`) | |
| | Noticias (WebView bloquea HTTP: `ERR_CLEARTEXT_NOT_PERMITTED`) |

## Sistemas de progresión (servidor de revival)
| Sistema | Cómo funciona ahora |
|---|---|
| **Estamina** | Ilimitada: EP siempre llena, la arena también, y los pilotos de PvA pueden salir sin límite diario (`EVABF_UNLIMITED_STAMINA=0` restaura el sistema original). |
| **Esperas** | Mejoras sin tiempo de espera y saltar cuesta 0 gemas (`EVABF_NO_WAIT=0` para el original). |
| **EXP de batalla** | Al ganar, cada EVA/piloto del equipo recibe `max(50, poder_recomendado/100)` EXP (las etapas del cliente traen EXP 0). |
| **Curva de niveles** | Nuestra (la original se perdió): de L a L+1 hacen falta `100 + 50·(L-1)` EXP. Nivel máximo según rango (`menu_rank_table`: 75 → 100). |
| **Mejora (強化)** | 4 salas por tipo (LCL para pilotos, materiales para EVAs), EXP del ítem (200/500/2000/5000), instantánea. |
| **Evolución (進化)** | Fragmentos + monedas según `menu_rank_table` (20 frag + 200 monedas para rango 2…). Si no tienes la unidad, 10 fragmentos la materializan. |
| **Tienda** | Fragmentos diarios (4 gratis, 4 por 10 gemas, 4 por 1000 monedas, rotan cada día), paquetes de monedas (10 monedas/gema), botiquines, tienda de medallas de la última temporada y tienda de armas (ARM). Precios propios en `game.py::shop_price`. |
| **Medallas / ARM** | Venían del PvP; ahora cada victoria da 10 medallas y 5 ARM (`WIN_MEDALS`, `WIN_ARM`). |
| Admin | `curl localhost:8770/admin/give/<ITEM>/<cantidad>` da ítems a todos los jugadores. |

| **Gacha (contenedores)** | Pestaña コンテナ con la última tanda (20): 絆コンテナ, キャラコンNEO+ y 3 "Special Pickup", ブキコンNEO de armas nuevas y Code-X (×1/×10/×11). La compra abre los contenedores al momento y el cliente muestra la cuadrícula de resultados. Precios: 100 gemas por contenedor, 10 % de descuento en paquetes de 10+ (`GACHA_PRICE_1/10`). |

### Diseño del gacha (propio: las tablas originales vivían en el servidor)
- **キャラコン**: 1 premio por contenedor. 15 % destacado del banner → 50 fragmentos (`surpriseLevel` 2, brillo azul); si no, fragmento aleatorio (pilotos 35 %, apoyos 30 %, EVAs 20 %) de 10, o 30 con un 5 % (brillo dorado).
- Destacados según lo que muestra cada banner: SPU3 = Shinji/Asuka/Mari [2023] + EVA-01[希望]; SPU4 = Rei(仮称)/Shinji/Kaworu + EVA-13[絶望]; SPU5 = Kaworu/Kotone/Asuka + Mark.06[約束の時].
- **絆コンテナ (SPU1)**: los 12 pilotos "絆" de 2023 como destacados, uno garantizado por cada 10.
- **ブキコン**: rareza = 2.º dígito del sufijo (★1-★5, 6 = EX), pesos 30/25/20/13/9/3; 20 % de pickup: armas temáticas 02(白)/09/08(白) o Code-X + ★5.
- Los sets de la tanda 20 también dan fichas `ITM_ESC_022` y el ticket `ITM_ESC_SET_K01` (para la tienda de canje).
- **Botón "Contenido" (提供割合) restaurado (2026-12-12)**: el cliente abre `<articleUrl><menu_web.url>` (p. ej. `info/cnt_chr_20_fh_spu3`) en un WebView. `server/articles.py` (ruta `GET /article/<path>`) genera la página desde la lógica real del gacha: contenido del paquete, destacados con su %, resto agrupado (pilotos/EVA/apoyos o rareza de arma) y listas completas desplegables. Idioma = `EVABF_LANG` (en el APK sale del archivo `lang` de app.zip; nombres de `data/text_<lang>.json`). Requiere `android:usesCleartextTraffic="true"` (targetSdk 31 bloquea HTTP: `ERR_CLEARTEXT_NOT_PERMITTED`), que `build_offline.py` añade al manifest. Páginas de banners viejos que ya no se venden muestran "no disponible en la versión offline".
- **Gemas farmeables (2026-12-12, subido a 500 el 2026-12-14)**: cada victoria paga 500 gemas (historia, Ground Zero y Ángeles; sin bono de perfecta). Aparecen en `gainedItems` de la pantalla de resultado. Configurable: `EVABF_WIN_GEMS`, `EVABF_PERFECT_GEMS`, `EVABF_RAID_GEMS` (`game.win_gems`). ~18-30 victorias = un paquete de 10 (900).
- **Popup de "completado" (2026-12-12)**: `battleResult.isAchievedCompletedMissions` hace que el cliente muestre el popup de recompensa del evento/capítulo (monto sacado del master). Se mandaba `won`, así que salía en cada victoria (Ground Zero "600 gemas", historia "100 gemas") sin pago. Ahora es True solo en la victoria que completa el evento/capítulo (`p['justCompleted']`), y la recompensa se paga en ese momento: Ground Zero `mission_complete_reward_id` directo (antes iba a Regalos); historia `menu_pvs.reward_group_id` (`game.pvs_chapters_check`, `pvsCompleted`), que nunca se pagaba: los capítulos ya terminados se pagan en la próxima batalla o episodio de historia.
- **Ground Zero repetible (2026-12-14)**: casi todas las etapas solo tienen `first_reward_id` (las drops repetidas vivían en el servidor perdido). Si la etapa ya está superada y no tiene `reward_id`, cada victoria vuelve a pagar los LCL / refuerzos (RFM) / monedas de su primera recompensa (`game.pve_repeat_reward`, `EVABF_REPEAT_MULT` multiplica). Gemas y fragmentos siguen siendo solo de la primera vez.
- **Selector de Ángeles (2026-12-14)**: el juego rota 3 Ángeles (4.º, 5.º, 10.º) en 20 temporadas `battle_pva`; todos los assets están en el pak. El cliente solo muestra el `pvaId` que anuncia `battlemodes`, así que el jugador elige en una página web: botón "Info" del Home (`news?view=app` → `articles.news_page`) o el `info/ang20` del raid; el enlace `/article/pva/select/<PVA_xxx>` guarda `pvaChoice` en el último jugador activo (`STATE['lastPid']`, el WebView no lleva sesión). Se anuncia la última temporada empezada de cada Ángel (`game.angel_seasons`: PVA_019 4.º, PVA_020 5.º, PVA_018 10.º). `pvaProgresses` incluye los niveles de los 3 (el raid reutiliza el playerInfo del login). En el cliente, `battle_pva.end_at` de todas las temporadas → 2099 (`tools/patch_pva_dates.py`, en `patch/pakchunk0_P`), si no las viejas salen como terminadas. Probado en juego: combate contra el 4.º Ángel OK.
- **Paneles de Battle Stories (2026-12-14)**: `T_UI_STM_TOP_001/005/007` (etiqueta + sinopsis dibujadas) traducidos con `tex_text.py` (nuevas opciones: `align`/`spacing` en el texto y `shade` = banda difuminada y oscurecida bajo la sinopsis). Títulos de capítulo acortados ("Cap. 5-1: …") y `UI_TEXT_28_1_0018` = "%d1\nSupéralo para desbloquear" (`tr_shorten.py`).
- **Banners de modos (2026-12-14)**: botones MAIN/SUB 01/SUB 02 (`T_UI_EventBanner_STM_M/P/S`) y tarjetas de Selección de batalla (`T_UI_STM_BATTLE_007`, `T_UI_PVE_KAIKOU_03`, `T_UI_PVA_EV01-03`) traducidos. Las tarjetas recortan la textura a x≈30–465: mantener el texto dentro. Nuevo `translation/key_overrides.json` = textos por fila (se aplica en `tr_batches.py build`) para acortar un texto compartido solo donde no cabe (título de la tarjeta de Ángeles `UI_TEXT_5_1_0001` = "Vs. Ángeles").
- **Banners de la Shop (2026-12-14)**: los 10 contenedores del lote 20 que vende la tienda offline (`ShopIcon/Texture/T_UI_SET_CNT_*`) y los 3 packs de botiquín (`T_UI_SET_ITM_DRK_000_1/25/30`) traducidos (`tex_specs.py`, helpers `_bn`/`_kit`). El arte ocupa x 52–460, y 100–412 de un 512×512 transparente: nueva opción `keep_alpha` en `do_inpaint` para que el relleno no borre la forma. Si se cambia el lote de contenedores en `game.shop_rows`, habrá que traducir los banners nuevos.
- **Watchdog del servidor (2026-12-14)**: `ServerProvider.java` relanza Python si muere (visto una vez: SIGSEGV del traductor ARM houdini en MuMu → el juego solo mostraba "Error de conexión"). `server.log` se reinicia en cada arranque de la app y acumula los reinicios.
- **Ground Zero (2026-12-14)**: los 11 banners de la lista de eventos (`EventBunner/T_UI_PVE_BANNER_MUGEN00x`, `_LCL/RFM/CIN/MIX_R001`, `Event/T_UI_EventBanner_KAIKOU_N/H`) traducidos. El panel derecho salía en blanco: el widget `BP_PvEEventSelectWidget` importa directamente `T_UI_EVENT_SELECT_BG_003` (perdida en el chunk 1). Nuevo `tools/rename_names.py` (renombra entradas del name map con cambio de longitud y corrige offsets del header y SerialOffset) → el import apunta a `DLC/LoginBonus/Texture/T_UI_LB_LOGO_HW01` (logo de un login bonus de 2020, sin uso), que `tex_text.py` repinta en modo nuevo `compose` como collage de los 8 banners traducidos. Comando: `MSYS_NO_PATHCONV=1 python -I tools/rename_names.py orig/.../PvEEventSelect/BP_PvEEventSelectWidget.uasset patch/pakchunk0_P/.../PvEEventSelect "/Game/Assets2D/Icon/Pvethumbnail/Bunner_BG/Texture/T_UI_EVENT_SELECT_BG_003=/Game/Assets2D/DLC/LoginBonus/Texture/T_UI_LB_LOGO_HW01" T_UI_EVENT_SELECT_BG_003=T_UI_LB_LOGO_HW01`. (`fix_missing_assets.py` también tiene ese override para la fila de `menu_banner`, que el widget no usa.)
- **Tienda de eventos (2026-12-14)**: las pestañas (BPW01–03, BONDS2022_03, MCS_S140) usan, vía `fix_missing_assets.py`, las texturas de `Icon/EventShop/Texture/`: `T_UI_PVA_EV01_Banner/Logo` («Vs. Ángeles ~Batalla con premio especial~»), `T_UI_PVE_2ANI_001_Banner/Logo` («¡Festival del 2.º aniversario! Dailies Frontline») y `T_UI_SDC_S09B_02_Banner/Logo` («Canje de Memory Cards»). Traducidas. Los Logo son texto sobre fondo transparente: nuevo modo `clear` en `tex_text.py` (vacía la caja a alfa 0 y dibuja). En los Banner hay que dejar libre la esquina inferior derecha (x>300, y>92 de 512x128): el juego pone ahí la insignia «Quedan N días».
- **Battle Pass (2026-12-14)**: banner vertical de la derecha (`Icon/BattlePassBanner/Texture/T_UI_BTP_RewardBanner_19C`, arte de la temporada 20) traducido. Botón «Recompensas del Battle Pass» acortado con `key_overrides.json` (`UI_TEXT_12_1_0006`: «Recompensas BP» / «Pass Rewards»).
- **Gemas pagadas (2026-12-14)**: el cliente comprueba por su cuenta el saldo «Pagado» antes de comprar artículos de solo gemas pagadas (p. ej. Botiquín paquete DX) y, con 0, mostraba «Faltan gemas» y mandaba a la tienda de gemas (sin artículos). `player_info` ahora informa todo el saldo como `purchasedGem` (y `freeGem` 0): el total no cambia, las gemas pagadas valen para todo y `pay()` ya cobraba el coste 3 de ese mismo saldo. Verificado: el paquete DX se compra y entrega 30 botiquines + 5,000 monedas. Su ventana «Contenido» (WebView `info/drk_1/25/30`, `menu_web`) ahora la genera `articles.item_sets_for()`: lista el contenido del SET_ con la descripción de cada objeto (tarda unos segundos en cargar la primera vez).
- **Historias de pilotos (2026-12-15)**: los títulos de episodio (`TEXT_PVS_STAGE_P001..P006_*`, 56 claves) se salían del botón y ocultaban el número de episodio. Acortados en `key_overrides.json` a «<nombre corto> ep. N» (máx. 24 caracteres; p. ej. «Voluntades unidas ep. 10» / «United Wills Ep. 10»).
- **SUB 02: Apoyo** nunca tuvo contenido en este build: `menu_pvs` solo tiene categoría 1 (MAIN, 6 capítulos) y 2 (SUB 01, 6 historias); no hay etapas, dramas (`MEM_PVE_` solo CH/PH y eventos) ni capítulos de categoría 3. Solo existen títulos provisionales `UI_TEXT_PVS_STORY03_001_001..005` («第一章 サポートメモリー用», «第二章»…). El botón queda bloqueado porque no hay nada que mostrar.

| **Tienda de eventos (イベントショップ)** | Botón "Event" del Home. Pestañas activas por fecha (las decide el cliente con `menu_shop_event_shop_tab`). Catálogos propios en `game.py::_event_catalogues`: メモリーカード交換所 (fichas `ITM_ESC_022`: fragmentos de destacados/絆, armas nuevas, materiales, 5000 monedas…), 絆チケット (1 ticket = 1 piloto 絆) y la del raid de Ángeles. Límites de compra por artículo (`eventBought`). |

Notas de la tienda de eventos:
- `eventshopItems` **solo** se envía en `/api/eventshop*`: en el login el objeto de la tienda del cliente (`NetManager+0x678`) aún es nulo y `UpdatePlayerInfo` crashea.
- Los banners de las pestañas BONDS2022 y BPW01-03 estaban en el chunk 1 perdido; `tools/patch_banners.py` los apunta a texturas existentes de la misma longitud (la columna `image` es un FString) y pone `chunkIdx` a 0.
- Pestañas del Battle Pass (BPW01-03): 8 armas "BP仕様" por 1 ticket `ITM_ESC_051B`; pilotos y EVAs (los que salen en las recompensas del BP) por 5 tickets `051F` / `051G`. Los tickets salen del propio Battle Pass.

| **Battle Pass** | Botón "BattlePass" del Home (`server/battlepass.py`). Pase activo = primer `IBP_*` sin cerrar (al reloj virtual 2023-06-20 es `IBP_020A`; desde el 29-06 `IBP_020B`, que no cierra nunca). 80 escalones de 1000 puntos (`point_by_battle_pass_step`). **ELITE gratis para todos** (era de pago real; `EVABF_FREE_ELITE=0` lo desactiva). Comprar escalones: 25 gemas cada uno. |

Diseño del Battle Pass (las reglas del servidor se perdieron):
- Las misiones solo existen como texto; cada una se asocia a un evento por palabras clave (`battlepass.mission_kind`): combate, victoria, victoria perfecta, racha, daño total/cuerpo a cuerpo/distancia/en Ángeles, habilidades de apoyo, sincro (SyncroBreakCount), compras en tienda, contenedores abiertos, Ground Zero, episodios vistos, mejoras de piloto. Las misiones de "Battle Fields" (PvP, ya no existe) cuentan cualquier combate (historia, Ground Zero, Ángeles).
- **El cliente nunca llama a `battlepass/missions`** (ningún blueprint lo usa): el servidor completa la misión y suma los puntos en cuanto se alcanza; el cliente muestra "BattlePass STEP UP" al comparar el playerInfo.
- Diarias: 8, se reinician con el cambio de fecha del juego. De temporada: se **añaden** semana a semana (acumulativas); como 20B no termina, al pasar su última semana empieza un ciclo nuevo.
- Rutas: `GET battlepass`, `POST battlepass/<pase>` (`masterRewardId`, `battlePassType` 1 free / 2 elite), `POST battlepass/rewards` (todo), `POST battlepass/step` (`advanceSteps`), `battlepass/missions[/id]`, `battlepass/missions/complete/all`.
- Admin de pruebas: `curl localhost:8770/admin/bp/<evento>/<cantidad>` (p. ej. `win/1`, `damage/5000`).

Pendiente aquí: venta/síntesis de armas, edificios.

## Cómo levantarlo
1. Servidor: `bash re/server/run.sh` (opciones: `EVABF_DATE="YYYY-MM-DD HH:MM"` reloj virtual UTC,
   `EVABF_SKIP_TUTORIAL=1` para cuentas nuevas). **Antes de reiniciar, matar instancias viejas**
   (en Windows varias instancias podían compartir el puerto; ya está desactivado `SO_REUSEADDR`).
2. `adb -s 127.0.0.1:16384 reverse tcp:8770 tcp:8770` (se pierde si se reinicia adbd, p. ej. `adb root`).
3. OBB de parche: `bash re/tools/build_patch.sh` empaqueta `re/patch/pakchunk0_P/` y lo sube.
4. Admin: `curl localhost:8770/admin/set/<campo>/<valor>` (p. ej. `tutorial/255`).

## Parches en el cliente (pak `pakchunk0_P` dentro de `patch.638...obb`)
- `PRJ/Config/DefaultEngine.ini`: `LocaterUrl=http://127.0.0.1:8770/servicelocation`.
- `BP_TitleWidget.uexp` @0x5BAC: `JumpIfNot 0x247` → `0x1fd6` (salta el descargador de DLC; el chunk 100
  de "DLC master" ya no existe y el instalador se quedaba esperando para siempre).
- `DataTables/menu_banner`: banners perdidos de la tienda de eventos apuntados a texturas existentes (`tools/patch_banners.py orig/PRJ/Content patch/pakchunk0_P/PRJ/Content`).
- (Desactivado, en `patch/disabled/`) tablas con `chunkIdx 1→0`.

## Protocolo y hallazgos clave
- `serverTime` = **timestamp Unix en segundos como string** (se parsea con `Strtoi64`).
- Sesión por cookie; claves JSON insensibles a mayúsculas (`iD`).
- Respuestas: `{serverTime,error,message,result:{gainedItems[],playerInfo{...}}}`.
- Fechas `FDateTime` en JSON: cadena ISO-8601; los `Int64` de tiempo van en segundos Unix.
- La caja de regalos solo muestra regalos si `badgeCounts.gifts > 0`.
- PvA: `battle_pva_enemy_parameter` (`PVA_xxx_PRM_FMn`) + `battle_pva_enemy_skill` → `pvaEnemy`; daño en `teamResults[].playerStat.unitStat[].totalDamage`.
- `EPlayerBattleResult`: 1 PerfectWin, 2 Win, 3 Draw, 4 Lose, 5 PerfectLose. En PvE `playerId` llega vacío.
- Las batallas usan **2 unidades por equipo**; si el slot 2 del preset está vacío, el menú crashea.
- `ETutorialId`: 25 Movie, 30 Battle1, 35 PilotGet, 40 BattleSelect … 125 PlayerName, 255 End.
- Chunk 1 (DLC) perdido: ~185 assets cosméticos (banners, pop-ups, iconos de tienda, 3 expresiones, 4 BGM).
- Stats de unidades: las curvas de crecimiento no están en el cliente; se escalan desde las tablas
  "fair match" (nivel 100 / rango 6) — ver `server/game.py::factor()`.

## Herramientas (re/tools)
| Script | Uso |
|---|---|
| `pak.py` | listar/extraer pak v11 |
| `reflect.py` → `data/structs_all.json` | 2 580 USTRUCT (esquemas JSON) |
| `endpoints.py` → `data/endpoints.json` | verbo/ruta/structs de ~125 endpoints |
| `enums.py` → `data/enums.json` | 1 131 enums con valores |
| `schema.py <Struct>` | árbol de un struct |
| `uasset.py <dt.uasset> [out.json]` | DataTable → JSON (todas en `data/master/`) |
| `kismet.py <bp.uasset> [func]` | desensamblador de bytecode Blueprint |
| `calls.py`, `xref.py` | llamadas de una función / referencias a una dirección en libUE4.so |
| `patch_chunks.py` | parche in-place de `chunkIdx` |
| `patch_banners.py` | redirige banners perdidos (chunk 1) a texturas existentes |
| `blcallers.py` | llamadas BL a una dirección en libUE4.so (requiere numpy) |
| `cycle.sh`, `autobattle.sh` | automatizar toques/capturas y combates en el emulador |
| `build_patch.sh` | reconstruir y subir el OBB de parche |

## Próximos pasos sugeridos
1. (hecho) battlemodes, Ground Zero, Ángeles, regalos.
2. Tutorial `PilotGet`: desensamblar `BP_HomeWidget` ("Begin Tutorial to Pilot Get") con `kismet.py`.
3. EXP/niveles, tienda gratuita, contenedores, edificios.
4. Noticias: servir HTTPS o desactivar el WebView.
5. Traducción: tabla `DataTables/text` (columna `en` ya existe con claves) + texturas con texto.

## APK offline (2026-12-09) — el servidor corre dentro del juego
`python -I tools/build_offline.py [--lang ja|es|en]` → `dist/offline/EvaBF_Offline_<lang>.apk/.xapk` (+ `LEEME.txt`).
- **Python en el APK:** paquete oficial "Android embeddable" de python.org 3.14.10 aarch64 (`work/python-android`). No trae ejecutable:
  `tools/make_pylauncher.py` arma a mano un ELF PIE arm64 mínimo (linker64, DT_NEEDED libpython3.14.so + libc.so, `_start` → `exit(Py_BytesMain(argc, argv))`;
  bionic exige section headers). Va como `lib/arm64-v8a/libevabfpy.so` (Android solo extrae `lib*.so` y solo deja ejecutar desde nativeLibraryDir).
  Los módulos de extensión van como `libpyext_<mod>.so` y `tools/offline/boot_main.py` (el `__main__.py` de `app.zip`) instala un finder que los carga.
- **Arranque:** `org.evabf.ServerProvider` (tools/offline/java; compilado con javac contra stubs propios + dex2jar → `classes2.dex`) es un `<provider>`
  añadido al manifiesto (apktool): se crea antes que la actividad, copia `assets/evabf/{python314.zip,app.zip}` a `files/evabf` si cambió `payload.ver`
  y lanza `libevabfpy.so -u app.zip`. El bootstrap descomprime server + `data/master`, base en `files/evabf/db/evabf.sqlite3`, `EVABF_BIND=127.0.0.1`,
  reloj 2023-06-20, `EVABF_TUTORIAL_START=30` (salta la película de apertura: en MuMu falla el decodificador y mediaserver no puede leer el OBB → pantalla negra).
- Firmado con la misma clave revival (`dist/evabf-revival.keystore`) → actualiza sobre la versión Revival.
- Probado en MuMu con datos borrados: verifica OBB → ToS → equilibrio → batalla 1 del tutorial, sin PC (log en `files/evabf/server.log` y `app/server/logs`).
- **Arreglos 2026-12-10 (probado en una instancia nueva de MuMu):**
  - "Desconectado" al reabrir: el servidor de la sesión anterior seguía vivo/congelado con el puerto → el nuevo fallaba al bindear y luego no quedaba ninguno.
    `boot_main.py` guarda `files/evabf/server.pid`, mata al anterior y espera el puerto; el servidor usa `SO_REUSEADDR` fuera de Windows.
  - Tutorial paso 75 ("construir un edificio") sin solares hasta reiniciar: el cliente solo crea los solares al cargar el mapa. `buildings.tutorial_areas()`
    (área ARE_001_001, que abre ITM_SRT_1 en el paso 66) existe desde el principio. Ayuda: `tools/offline/db_tutorial_rewind.py` para volver una cuenta al paso 65.
- OJO al probar en la instancia principal: `pm clear` cambia la identidad del cliente; la cuenta Shimmer se re-asignó al nuevo id `55d064ec-…`
  (respaldo `work/evabf.sqlite3.bak-20261209`). `adb reverse` y el servidor interno compiten por el puerto 8770 del dispositivo.

## Traducción EN/ES (desde 2026-12-07)
Decisión del usuario: el juego se distribuye **offline** (servidor local + instructivo para servidores privados) y se traduce al inglés y al español.
Los modos PvP (Battle Fields, Battle Zone, aniquilación multijugador) quedan bloqueados con el texto "Modo online / no disponible".

- **Textos**: `DataTables/text` (45 514 filas, columnas `ja`/`en`; `en` solo tenía claves `EN_...`). `tools/text_patch.py <lang>` reescribe la tabla
  (el ida y vuelta sin cambios es idéntico byte a byte) y pone la traducción en **las dos columnas**. Ajusta SerialSize del export y BulkDataStartOffset.
- **Cola de trabajo**: `tools/tr_batches.py export|status|build <lang>`. `translation/src/<grupo>_NNN.json` = japonés único (deduplicado, `_keys.json` mapea id→filas);
  la traducción hecha va en `translation/done/<mismo nombre>.json` `{id: {en, es}}`. Grupos por prioridad: `a_ui` (7), `b_items` (18), `c_events` (7), `d_story` (78), `e_rest` (1).
  `translation/gen/*.py` generan los `done` (patrones como "Xを編成してクリア", rangos de ranking...; `common.py` tiene nombres y memoria de traducción `tm()`).
  Glosario en `translation/GLOSARIO.md`.
- **Fuentes**: tienen todos los acentos del español. El japonés es mucho más compacto: el texto traducido desbordaba las cajas. `tools/font_condense.py`
  estrecha al 80 % solo los glifos latinos de FOT-NewRodinProN-M/EB y MatissePro-EB-Shrink (los `.ufont` modificados van al parche) → todo entra. `tools/tr_width.py` marca líneas muy anchas.
- **Probar**: `python -I tools/tr_batches.py build es && python -I tools/text_patch.py es && bash tools/build_patch.sh` y reiniciar el juego.
- **Texturas con texto (2026-12-10):** `tools/tex.py` lee/escribe Texture2D cocinadas (ASTC 6x6 + ETC2 por textura; mismos tamaños → se
  reemplazan los bytes en el sitio; Python 3.14 con texture2ddecoder/etcpak/astc-encoder-py/Pillow/opencv). `tools/tex_sheets.py` hace hojas de
  contacto numeradas (work/texsheets) para encontrar texto japonés. `tools/tex_text.py <lang>` + `tools/tex_specs.py` redibujan el texto
  (modos mask / label con colores muestreados y subtítulo conservado / inpaint con OpenCV, también del canal alfa) → `patch_tex/<lang>/`,
  que `build_offline.py` mete en el OBB. Hecho (45): 失敗/成功, 防衛設備発動, resultados (勝利, 敗北, 完全勝利, 完敗, 引き分け + glows),
  作戦報告/使徒殲滅, フレンド, 初回報酬, botones ショップ/BattlePass, tipos de enemigo de Ground Zero. Pendiente: ~1200 banners promocionales
  (tienda/gacha, eventos de Ground Zero, pestañas de la tienda de eventos, bonos de login, tarjetas de modo).
- Pendiente (antes): texturas con texto (banners como ショップ, BattlePass シーズン1, tarjetas de modos), ítems/armas, eventos e historia; un OBB por idioma para distribuir.

## Bugs corregidos
- **Selector de equipos (編成) crasheaba al pasar de equipo** (`FPRJMenuModelWidgetPilotLoadedAction::UpdateOperation`, puntero nulo): los equipos 2-5 tenían EVA/piloto `None`. `game.init_player` ahora crea los `preset_count` (5) equipos y rellena cualquier hueco con las unidades iniciales (EVA-01 + Shinji, EVA-02 + Asuka). Se aplica solo a las cuentas existentes.
- **Evolución (進化): tocar un personaje solo hacía "rebote".** Tocar un personaje propio abre la evolución solo si tiene los fragmentos del siguiente rango (si no, el rebote es lo normal). Los no obtenidos nunca abren nada: el servidor original convertía los fragmentos en la unidad al llegar a `profileDetail.shardMaterializingCriteria`, que no enviábamos (por eso salía "10/0"). Ahora se envía (rango 1 de `menu_rank_table` = 10 fragmentos) y `game.materialize_shards` crea la unidad automáticamente y descuenta los fragmentos (en cada playerInfo). Probado: aparecieron 5 pilotos y 1 EVA, y Kotone evolucionó a rango 2 (200 monedas + 20 fragmentos).
- **Armas (武器): flechas verdes pero no se podía hacer nada.** Faltaban `POST /api/warehouse/weapons/synthesis` y `/sell`. Síntesis (`game.synthesize_weapons`): el cliente manda `baseWeaponId` + `materialWeaponIds` (base + N de la misma rareza y categoría, N y coste en monedas según `menu_item_weapon_synthesis`; ★1 = base + 4 y 150 monedas) → arma `synthesised_weapon_id` (una estrella más). Venta (`game.sell_weapons`, cuerpo `weaponIds`): `sale_price` de cada arma en 引取証 (ARM). Las armas borradas se envían una vez con `deleted: true`. No se aceptan armas equipadas (las de serie de cada EVA, 取外し不可) ni bloqueadas; las flechas verdes las cuentan igualmente. Probado: síntesis ★1→★2 SMG (-150 monedas) y venta de 2 ★1 (+2 ARM). Pendiente: `warehouse/gears/sell` (existe en el cliente, no implementada).
- **Mejora de EVA (強化 → エヴァ) no hacía nada** (la de pilotos sí). El cliente manda el ID de la EVA en minúsculas (`"masterItemEvaId": "eva_002_005"`) y `game.find_unit` comparaba con mayúsculas/minúsculas → la mejora se rechazaba sin error y nunca llegaba el `PUT .../end`. Ahora `find_unit` y `find_enhancement` ignoran mayúsculas y la mejora guarda el ID canónico. Probado con la misma petición: EVA_002_005 nivel 2 → 3.
- **Lista de armas (倉庫 → 武器一覧):** según su blueprint (`BP_StorageWeaponWidget`), tocar un arma no hace nada; **solo la pulsación larga** abre `BP_DialogWeaponDetailsWidget` (detalles + candado), que manda `PUT /api/warehouse/weapons/<weaponId>` `{"locked": bool}`. Esa ruta faltaba: añadida (también `warehouse/gears/<id>`, aunque no hay datos maestros de "gears": el sistema nunca se usó). Probado con curl: bloquear/desbloquear y un arma bloqueada no se puede vender ni usar en síntesis. Probado también en el juego por el usuario.
- **Crash al abrir "Comprar gemas" (2026-12-12):** Google Play responde "billing no soportado" (la app no está en Play) con lista nula y
  `GooglePlayStoreHelper$d.a` hacía `list.toString()` → cierre al escritorio. `build_offline.py` (`SMALI_PATCHES`) lo cambia por
  `String.valueOf(list)`: la ventana abre vacía. "Comprar TOY" solo abre el navegador (sitio muerto), sin crash.
- **Cambio de armas (武器変更): ranuras desplazadas, sin arma cuerpo a cuerpo y "se equipa pero no".** El cliente (`GetEvaEquipWeaponMasterID(eva, categoría)`) lee `evas[].weaponIds` **indexado por `EWeaponCategory`**: `weaponIds[0]` = cuerpo a cuerpo, `[1]` = HND, `[3]` = ASR, `[9]` = STG, `[10]` = GLC…; 0 = vacío. (Con EVA-02 parecía "posicional" porque HND/SMG/ASR = 1/2/3.) Además quitar un arma usa otra ruta: `PUT /api/equipments/weapon/<eva>/<id>/unequip`, que no existía (el cliente lo quitaba en pantalla y el servidor no → se desincronizaban). Arreglo en `game.py`: `WEAPON_CAT` con GLC=10 y LMG=11; `slot_cats` (0 + categorías del `menu_tactical_set`); `normalize_eva_weapons` (en cada playerInfo: coloca cada arma en su índice de categoría, quita las que la EVA no admite y da **una vez** el arma cuerpo a cuerpo); `equip_weapon` (reemplaza la de esa categoría; si viene de otra EVA, intercambio) y `unequip_weapon` (no deja quitar cuerpo a cuerpo ni la primera categoría del set: 取外し不可). `battle_eva_state.close_weapon` viene vacío en el maestro: el arma cuerpo a cuerpo de cada EVA sale de sus copias enemigas en `battle_pve_enemy_state` (`default_melee`). Probado en el juego con 第13号機 (lanza/HG/SG/GLC/AR/AC en su sitio). Batallas probadas por el usuario con el formato nuevo: 2 victorias en Stage 1-8 con 第13号機 (`[lanza, HG, 0, AR, 0, AC, 0, 0, 0, SG, GLC]`) y 2号機 S型 (con hueco en el índice 5), sin errores.

## Modo producción del servidor (2026-12-07)
Guía completa: `re/docs/servidor-publico.html` (publicada como artifact privado).
- `EVABF_DEV=1` = desarrollo local (como hasta ahora: admin abierto, log completo que usa `tools/cycle.sh`, tracebacks). **Para trabajar con el emulador arrancar con `EVABF_DEV=1 bash server/run.sh`.**
- Sin `EVABF_DEV` = producción: `/admin/*` solo con cabecera `X-Admin-Token` = `EVABF_ADMIN_TOKEN` (sin token configurado, desactivadas); log de una línea por petición con rotación (`EVABF_LOG_MAX_MB`, 20); error 500 sin detalles.
- Login atado a la instalación: además del ID exige el `playerUid` o el `deviceId` guardados al crear la cuenta (error 401 si no coincide). Las cuentas antiguas adoptan los de su siguiente login.
- Probado: 403 sin token / token malo, 200 con token, 401 con ID ajeno, login normal del juego y partida en modo producción.
- **Persistencia en SQLite** (`server/storage.py`, `server/data/evabf.sqlite3`): una fila por jugador; cada guardado escribe solo al jugador de la petición (o a todos en rutas admin). `players.json` se importó y quedó como `data/players.json.pre-sqlite.bak`. **Para editar cuentas a mano**: `python server/storage.py export x.json` → editar → con el servidor parado `python server/storage.py import x.json`.
- **Costes en el servidor**: edificios (`buildings.costs`/`_pay`: monedas, materiales, plano; con `/purchase` lo que falte se paga en gemas a las tasas maestras) y saltar esperas de contenedores, mejoras y edificios (`game.skip_cost`: gemas por hora restante, 0 con NO_WAIT). Probado en el juego: parque = 20 monedas + 4 gemas, igual que calcula el cliente.
- **Límite por IP** (`EVABF_RATE` 8/s, `EVABF_BURST` 60, 429; IP real vía X-Forwarded-For detrás del proxy; desactivado en DEV).
- **Transferencia de cuenta**: `GET /admin/transfer/<id>` (con token) emite contraseña de un uso (7 días, 5 intentos); `POST /api/player/migration/password` mueve la cuenta al nuevo dispositivo (error 40014 = "IDかパスワードが無効です"). Probado con curl; falta probarlo desde la pantalla データ引継ぎ con un segundo dispositivo.
- `servicelocation` devuelve `https://` cuando el proxy manda `X-Forwarded-Proto: https`.

## Release para jugadores (2026-12-07)
`python tools/build_release.py` genera en `re/dist/`:
- `ebf-revival-aligned-signed.apk`: APK original con `libUE4.so` parcheado (tutorial), sin la firma de Google Play, alineado y firmado (v1/v2/v3) con la clave del revival `dist/evabf-revival.keystore` (alias `evabf`, contraseña `evabf-revival`). **Guardar esta clave**: futuras versiones deben firmarse con ella para que los jugadores actualicen sin reinstalar.
- `EvaBF_Revival_1.1.38.xapk` (1,35 GB): APK + icono + OBB principal + OBB de parche del revival; se instala con cualquier instalador de XAPK.
- Probado en MuMu: hay que desinstalar el original (firma distinta). Para conservar la cuenta: respaldar `/data/data/com.mobcast.games.ebf` (ahí está `login-identifier.txt`) y los OBB, reinstalar, restaurar con `chown` al nuevo UID + `restorecon`.
- **Antes de distribuir**: el OBB de parche apunta a `http://127.0.0.1:8770` (servidor local vía `adb reverse`). Para jugadores reales hay que cambiar `LocaterUrl` en `patch/pakchunk0_P/PRJ/Config/DefaultEngine.ini` a la dirección pública del servidor, `bash tools/build_patch.sh` y volver a generar la release. Con este APK ya se puede quitar `EVABF_SKIP_TUTORIAL=1` del servidor.

## Tutorial (2026-12-07) — COMPLETO (0 → 255) con el libUE4 parcheado
- **Causa del atasco en los menús:** `UPRJMenuResourceRegistry::AddAssetLoader` aceptaba rutas vacías (banners tipo 6 pedidos con ruta ""), `UPRJAssetLoader::TryAsyncLoad` fallaba sin avisar al registro y su delegado "todo cargado" no volvía a emitirse → ningún diálogo de tutorial (`UPRJTutorialWidget`) aparecía. Encontrado leyendo la memoria del juego en vivo (`tools/memread.py`, `tools/probe_registry.py`).
- **Arreglo (parche binario):** `tools/patch_libue4.py` → `AddAssetLoader` ignora rutas de menos de 2 caracteres (code cave en el relleno tras el segmento r-x, 0xb7fca10). Se instala reemplazando `/data/app/.../lib/arm64/libUE4.so` (root; copia original en `/data/local/tmp/libUE4.so.orig`). Para distribuirlo hará falta un APK reempaquetado/firmado.
- Además (datos): `tools/fix_missing_assets.py` redirige 260 rutas a texturas perdidas (menu_banner, drama_asset, popups, cdata) y `tools/fix_name_refs.py --banner-ids` los IDs de banner inexistentes (login bonus, menu_pve, pestañas de tienda). No usar en menu_banner_period.
- **Sistemas nuevos que el tutorial necesitaba:**
  - `server/containers.py`: contenedores de batalla (4 ranuras, `slotNumber` 0-based, `containers/<id>`, `/end`, `/skip`; los abiertos se envían una vez con `deleted:true`). El del tutorial da 10 fragmentos de Misato (CHR_MST_001) y la crea y equipa como apoyo (la batalla 3 la invoca). Revival: cada victoria tiene 50 % de dar un contenedor Bronce/Plata/Oro.
  - `server/buildings.py`: NERV nivel 1, las áreas se desbloquean con su "objeto extraño" (`strangeThings`, ITM_SRT_1 se da en el paso 66) y sus edificios aparecen como solares nivel 0; construir/mejorar (`buildings/<id>[/purchase]`, `/end`, `/skip`, `/collect`). Producción de recursos aún no.
  - `server/dramas.py`: episodios de la ciudad (`GET dramas`, `POST dramas/<id>`): 2 por edificio construido, primero los de recompensa de objeto (los de afinidad/mental abren un diálogo de "memoria" que se queda trabado: parámetros de piloto aún no simulados).
  - `POST presets/<n>` ahora guarda el equipo.
- Probado entero (cuenta "Shimmer"): batalla 3 con Misato de apoyo, SO, "deslizar arriba y mantener" (gesto real), Battle Pass (105), mejora de piloto (110-112), tienda (116-117: compra de contenedores 絆 ×10), cambio de arma (120-121), nombre (125-126) → 255.
- Rutas nuevas tras el tutorial: `PUT equipments/weapon/<eva>/<weaponId>` (alterna equipar/quitar; actualiza `evas[].weaponIds`; el cliente no envía la ranura, se añade al final) y `PUT player/profile` (nombre, icono, título).
- Pendiente: `loginbonuses` (bono de login real), producción de edificios, recompensas de afinidad/mental de los episodios, ranura exacta de arma, APK firmado con el libUE4 parcheado (sin él el tutorial se queda en el paso 35 → de momento el servidor sigue con `EVABF_SKIP_TUTORIAL=1` para cuentas nuevas).
- Recorrido: 35 → 36 → 40 → 45 → 50 (batalla 2 local) → 55 → 60 (contenedor) → 61 → 65 → 66 → 70 → 75 (construir BLD_1_006) → 76/77 → 80/81 (episodio) → 85/86 (equipo) → 90 → 95 (batalla 3: apoyo y SO OK; el paso "deslizar arriba y mantener" requiere el gesto real). Falta probar 100…255 (pilot level up, tienda, armas, nombre).

## Tutorial PilotGet (35) — investigación en curso (2026-12-06)
- Síntoma: en los menús (Home paso 35, Selección de batalla paso 40) la pantalla se oscurece y el diálogo TUT_xxx nunca aparece. Los punteros "TAP" sin texto sí funcionan (36 → 40 avanza).
- Causa raíz identificada: `UPRJTutorialWidget::Init` pide sus texturas al `UPRJMenuResourceRegistry` y espera su delegado "todo cargado", que solo se emite cuando la lista de cargas pendientes (registry+0x240/0x248) queda vacía. Leyendo la memoria del juego en vivo (`tools/memread.py`: GEngine+0xde0 → GameInstance, +0x3b0 weak → MenuResourceActor, +0x220 → registry) hay **2 loaders pendientes con ruta "."** (ruta vacía): `TryAsyncLoad` falla pronto y nunca avisa al registro.
- Las peticiones Banner/Image/Audio no validan la ruta vacía (las de drama sí). Primer sospechoso: `UPRJLoginBonusWidget::RequestResourceLoad` (IDs de banner inexistentes en menu_login_bonus). Ya parcheado (`tools/fix_name_refs.py --banner-ids`, también menu_pve y menu_shop_event_shop_tab), más rutas perdidas en menu_banner/drama_asset/popups/cdata (`tools/fix_missing_assets.py`), pero **sigue atascado**: falta identificar quién crea los 2 loaders vacíos (siguiente paso: volver a leer los loaders tras el parche; mirar el tipo de recurso en el objeto loader; o parchear `AddAssetLoader` en libUE4.so para ignorar rutas de longitud < 2).
- No usar `--banner-ids` en menu_banner_period (su columna `id` son ranuras, no banners).
- Mientras tanto las cuentas se saltan el tutorial (`EVABF_SKIP_TUTORIAL=1`, `admin/set/tutorial/255`).
