# Evangelion Battlefields (エヴァBF) — Análisis inicial (2026-12-06)

## Paquete
- XAPK APKPure v1.1.38 (versionCode 638), `com.mobcast.games.ebf`, Mobcast. minSdk 23 / target 31.
- APK 58 MB: solo `arm64-v8a`. `libUE4.so` 203 MB **con símbolos C++ (~432k)**. Java = launcher UE4 + SDKs (Adjust, Facebook, Pushwoosh, Billing, Firebase).
- OBB 1.29 GB (zip sin compresión):
  - `PRJ/Content/Paks/pakchunk0-Android_Multi.pak` (1.16 GB, fecha 2023-05-18)
  - `PRJ/Content/Movies/NGE_Intro_HIGH.mp4`
  - `PRJ/Config/google-services.json`

## Motor
- Unreal Engine 4.26/4.27, proyecto `PRJ`, CL 390110. Pak v11, compresión Zlib.
- **Sin cifrado**: índice y los 43 262 archivos en claro. `tools/pak.py` lista/extrae.
- Propiedades sin versión (unversioned) → para leer DataTables hacen falta los esquemas (mappings) sacados del binario.

## Contenido (pak)
- Assets3D/Character 1.1 GB, Icon 1.3 GB, Props, Environment, Audio (BGM, voces, DRAMA-2D/3D), Sequences (cinemáticas), 328 mapas.
- DataTables maestras completas en el cliente (~130 tablas): pve, pvs, pva, mpva, pvp/arena, drama, tienda, battle pass, login bonus, edificios, etc.
- `DataTables/text`: ~43 500 textos en japonés (~814 000 caracteres) con claves (EN_*, MEL_*). Es el texto principal a traducir (no se usa .locres de UE).
- Historia: Main Story caps. 1–6 (MEL_PVE_CH001–006), ~93 etapas PvS, dramas de personajes (MEL_F/S/M/P/B/C/D…), eventos (aniversarios 2021/2022…).
- ~4.7 % de referencias de assets de las tablas no están en el pak (sobre todo iconos de armas) — probablemente contenido no lanzado o descargable.

## Red
- Arranque: `GET https://evangelion-battlefields-api.evabf.net/servicelocation` → **dominio muerto (NXDOMAIN)** → "通信エラー".
- API REST JSON, `Authorization: Bearer`, cabeceras `X-APP-VERSION`, `X-MASTER-HASH`, `X-MESSAGE-ID`, `X-CLIENT-TIMESTAMP`.
- ~120 endpoints conocidos por nombre (clases `UPRJGameServerRequest_*`), p.ej. player/login, pve, pve/end, pvs/pve, pva/battle, arena/*, shop/items, gifts, battlepass/*, friends/*.
- Estado del jugador 100 % en servidor; datos maestros en cliente.
- Multijugador en tiempo real (PvP, MPvA): servidores dedicados UE (DGS) + WebSocket/JSON-RPC para matchmaking; existe lógica de bots.
- La lógica de GameMode está compilada en el cliente (posible base para servidor local/listen).
- DLC/parches vía PRJHTTPChunkInstaller (S3). El OBB ya trae la carpeta DLC.

## Emulador
- MuMu, ADB `127.0.0.1:16384`, Android 15, ABI x86_64 con traducción arm64. Sin root (activable).
- El juego arranca hasta el título; al tocar → error de comunicación.
