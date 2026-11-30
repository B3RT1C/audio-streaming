# Roadmap (posterior a v0.6.2)

**Versión actual: web 0.6.2, backend 0.5.4** (desplegada en el mini PC). Resumen de lo entregado de 0.5.1 a 0.6.2: [releases/v0.6.2.md](./releases/v0.6.2.md). Las notas detalladas de la época 0.4.0 siguen en [RELEASE.md](./RELEASE.md).

**Renumeración (1 dic 2026):** las versiones 0.5.x y 0.6.x se usaron para mejoras de uso diario de la web (carátulas, cola, Me gusta, reorganización de la interfaz, búsqueda, Inicio y escucha sin conexión). Por eso lo que antes era 0.6 (testing) pasa a **0.7**, desktop a **0.8**, usuarios a **0.9** y sincronización a **0.10**. El hito 1.0 no cambia.

El contrato HTTP está en el backend:

[docs/openapi.yaml](https://github.com/B3RT1C/audio-streaming-backend/blob/main/docs/openapi.yaml)

Versionado: [VERSIONING.md](./VERSIONING.md). **`v1.0.0`** = desktop usable + sync mini-back ↔ backend central.

## Objetivo

Biblioteca rica en web, luego desktop con mini-back y sincronización al central. Después: más clientes, carátulas y avisos de novedades vía APIs externas.

## Qué juntó v0.2.0

El plan anterior repartía el refresco de UI (0.2), la metadata (0.3) y las playlists (0.4). Salió junto:

- Refresh de la UI web.
- Parte de la metadata de la pista: artista, álbum, duración y número de pista. El título secundario, la tabla de artistas y los tags salieron después, en 0.3.0.
- Playlists: CRUD, añadir, quitar y orden. Los tags de playlist salieron en 0.3.0.
- El player ya baraja la cola y repite. La búsqueda `q` no sustituye a los filtros por campo: esos, el `q` de playlists y artistas, y el shuffle con semilla salieron en 0.4.0.

## Camino a 1.0 (`0.3` → `0.10`)

De 0.3.0 a 0.6.2 está entregado. El trabajo abierto empieza en 0.7.0 (testing).

### v0.3.0 — Título secundario y tags (entregada)

- Título secundario (p. ej. otro idioma).
- Tabla de artistas.
- Tags en **canciones**, **artistas** y **playlists** (modelo, API y UI de edición).
- Migración Flyway: `V3__app_0_3_0_secondary_title_artists_and_tags.sql`.

### v0.4.0 — Filtros y reproducción aleatoria (entregada)

- Filtros por `title`, `artist` y por `tag`, `artistTag` y `playlistTag` (repetibles, combinados con AND).
- `q` en `GET /playlists` y `GET /artists`.
- `shuffle` con `seed`.
- En la web, botón **Aleatorio**.
- Sin migración nueva. El player de 0.2.0 ya barajaba la cola y repetía (una o todas); este punto cierra el aleatorio con semilla junto a los filtros.

### v0.4.1 — Tags con tipo y filtro unificado (entregada)

- Las etiquetas pasan a tener tipo. Tipos del sistema, fijos, que no se pueden borrar ni renombrar: artista, género, álbum, año e idioma. Además, etiquetas libres creadas por el usuario (tipo libre / usuario), que sí se pueden crear, renombrar y borrar.
- Las etiquetas de sistema se generan a partir de los datos existentes (artista y álbum de la canción, año y género de los metadatos del fichero) sin modificar títulos ni el texto de artista importado. El idioma se asigna a mano.
- Artistas y playlists siguen siendo entidades propias (ficha, orden, estadísticas futuras), pero el filtro los trata como un tipo más.
- Buscador y filtro unificados, con prefijos (p. ej. `artista:`, `género:`, `álbum:`, `año:`, `idioma:`, `playlist:`, y etiquetas libres sin prefijo o con `#`), combinables con AND, con autocompletado y chips de color por tipo.
- Compatibilidad con los parámetros de 0.4.0.

### v0.5.0 — Escucha y estadísticas (entregada)

- Eventos de reproducción (tiempo escuchado, conteos).
- Rankings: artistas, canciones, tags, playlists; por días, meses, años.
- Antes de usuarios: stats de la instancia; con usuarios (0.9) pueden pasar a por usuario.

### v0.5.1 – v0.5.7 — Uso diario de la web (entregadas)

- Carátulas reales (`GET /audios/{id}/cover`, backend 0.5.1–0.5.2) en listas, reproductor y pantalla de bloqueo; portada de playlist (`coverAudioId`, backend 0.5.4).
- Cola: «Reproducir a continuación», «Añadir a la cola», quitar canciones, «Vaciar cola»; la cola y la posición se recuerdan al recargar; temporizador para dormir.
- «Me gusta» con corazón; selector «Ordenar» en Biblioteca; atajos de teclado en escritorio.
- Sesiones DJ y recopilaciones ocultas de la Biblioteca normal y del aleatorio, con botón para verlas.

### v0.6.0 – v0.6.2 — Organización de la interfaz (entregadas)

- 0.6.0: navegación Biblioteca / Buscar / Playlists / Artistas (+ «Más» en móvil), filtros plegados, «Reproduciendo» con cola lateral en escritorio y gestos en móvil, volumen recordado.
- 0.6.1: «Buscar» separado de la Biblioteca, con búsquedas recientes y resultados agrupados (playlists, artistas, canciones).
- 0.6.2: «Inicio» (accesos a playlists, escuchado hace poco, lo más escuchado, añadido recientemente) y escucha sin conexión en el móvil (Cache Storage + service worker; requiere HTTPS).

### v0.7.0 — Testing más sólido (antes 0.6.0)

- Backend: Karate (contrato / API).
- Frontend: Playwright (+ Cucumber si encaja).
- Humo e2e estable. El Jenkins de la época 0.1 está parado; ver [jenkins-ci-cd.md](./jenkins-ci-cd.md).

### v0.8.0 — Desktop + mini-back local (antes 0.7.0)

- App desktop con mini-back local (mismo contrato OpenAPI en localhost).
- `PlaybackResolver` elige URL local si el fichero está en caché.

### v0.9.0 — Usuarios (antes 0.8.0)

- Cuentas / auth cuando ya existe otra plataforma además de web (desktop).
- Ownership de playlists y preferencias.

### v0.10.0 — Sincronización (antes 0.9.0)

- Sync entre backend central y mini-back desktop (`sync/status`, checksums, reconcile).
- Reglas de diseño:
  1. El player no conoce sync ni URLs concretas.
  2. El mini-back local replica el contrato del back central.
  3. La sincronización corre en background y no bloquea la reproducción.
  4. Sin paquete shared: cada cliente HTTP contra el OpenAPI del backend.

## v1.0.0 — Desktop + sync listos

Hito (no feature nueva obligatoria): versión **desktop** usable y **sincronización** mini-back ↔ backend en verde.

- Tags / OpenAPI / Maven / npm en `1.0.0`, [RELEASE.md](./RELEASE.md) actualizado; archivar la previa en `releases/vX.Y.Z.md`.
- A partir de aquí, breaking changes de API con más rigor semver.

## Post-1.0

### v1.1.0 — Mobile

- Cliente mobile + mini-back adaptado; reutiliza sync.
- Mientras tanto, la web ya es instalable (PWA) y desde 0.6.2 guarda playlists para escuchar sin conexión cuando se abre por HTTPS.

### v1.2.0 — TUI

- Cliente terminal contra la misma API.

### v1.3.0 — Carátulas

- Covers de canciones (API + UI en clientes existentes).
- Adelantado en parte: desde 0.5.1 la web muestra la carátula incrustada en el fichero (`GET /audios/{id}/cover`). Queda buscar carátulas externas para los ficheros que no la traen.

### v1.4.0 — Avisos de novedades de artistas

- Detectar lanzamientos nuevos vía APIs **Spotify**, **YouTube** y **SoundCloud**.
- Complejidad: OAuth/credenciales, rate limits, identidad de artista, jobs, bandeja de avisos.
- Depende de metadata de artistas (0.3+) y usuarios/preferencias (0.9+).

## Transversal / ops

- **Logs** (auditoría / ops): tras usuarios o junto a desktop; no bloquea el camino a 1.0.
- Testing: adoptar en 0.7 y mantener en releases siguientes.
