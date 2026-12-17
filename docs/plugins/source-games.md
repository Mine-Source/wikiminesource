# SourceGames

**Sistema de minijuegos, arenas y eventos programados para servidores Minecraft.**

SourceGames permite crear arenas, validar su configuración y gestionar partidas desde un panel. Incluye modalidades competitivas, eventos automáticos, perfiles, rankings y recompensas.

**Versión candidata documentada:** 1.4.4. La Release visible 1.4.2 está marcada como pre-release y el README pide usar el artefacto de Actions de la candidata 1.4.4, no aquel JAR antiguo.

- Repositorio: [Mine-Source/Source-Games](https://github.com/Mine-Source/Source-Games)
- [GitHub Actions](https://github.com/Mine-Source/Source-Games/actions)
- [Releases](https://github.com/Mine-Source/Source-Games/releases)
- [Documentación de producción](https://github.com/Mine-Source/Source-Games/blob/main/PRODUCCION.md)

## Requisitos y compatibilidad

| Elemento | Requisito |
|---|---|
| Minecraft / servidor | Paper 1.21.11 |
| Java | 21 |
| Vault | Opcional para recompensas de dinero |
| PlaceholderAPI | Opcional |
| Folia | Descriptor declara `folia-supported: false` |
| Persistencia | SQLite y archivos de datos/recuperación según el subsistema |

La documentación de proyecto describe Paper. No presupongas soporte Spigot o Folia.

## Los ocho minijuegos documentados

| Juego | Jugadores | Duración predeterminada documentada | Objetivo |
|---|---:|---:|---|
| Sumo | 2–8 | 180 s | Empujar a los rivales y ser el último sobre la plataforma |
| Knockback FFA | 2–16 | 240 s | Obtener bajas con un cetro de retroceso |
| Boxing | Exactamente 2 | 120 s | Ganar alcanzando el número configurado de golpes |
| Parkour Race | 1–12 | 300 s | Llegar primero a meta, usando checkpoints |
| Dropper | 1–10 | 240 s | Caer por una torre de obstáculos hasta la zona de aterrizaje |
| TNT Run | 2–16 | 240 s | Sobrevivir mientras desaparece el suelo |
| Spleef | 2–12 | 240 s | Romper el suelo para que los rivales caigan |
| Block Party | Según configuración | Según configuración | Seguir la mecánica de colores/bloques y sobrevivir a cada ronda |

Los límites y duraciones pueden variar si el administrador edita los archivos de cada juego.

## Jugadores: comandos

| Comando | Uso |
|---|---|
| `/games` | Menú de minijuegos y eventos |
| `/games join` | Inscribirse al evento actual |
| `/games leave` | Salir |
| `/games lobby` | Ir al lobby general |
| `/games profile` | Perfil, victorias, partidas, puntos y racha |
| `/games top [métrica] [juego]` | Rankings por victorias, puntuación, puntos o partidas |

Aliases: `/sg` y `/sourcegames`.

## Administración y arenas

`/games admin` abre el panel administrativo. Permite gestionar:

- Lobby general.
- Minijuegos habilitados.
- Arenas y límites.
- Spawns, metas y checkpoints.
- Eventos, inscripción y horarios.
- Recompensas.
- Reglas de juego.
- Sonidos, action bar, títulos y mensajes.
- Verificación de integridad de arena.

Comandos administrativos:

| Comando | Función |
|---|---|
| `/games admin start [arena]` | Iniciar evento |
| `/games admin cancel` | Cancelar evento/partida |
| `/games admin toggle <juego> on|off` | Activar/desactivar modalidad |
| `/games admin reload` | Recargar configuración, textos y menús |
| `/games admin migrate` | Mostrar vista previa de migración |
| `/games admin migrate apply` | Aplicar migración |
| `/games admin arena list` | Listar arenas |
| `/games admin arena create <nombre> <juego>` | Crear arena |
| `/games admin arena pos1 <nombre>`, `pos2` | Marcar esquinas |
| `/games admin arena setbounds <nombre>` | Aplicar límites |
| `/games admin arena addspawn <nombre>` | Añadir spawn |
| `/games admin arena clearspawns <nombre>` | Borrar spawns |
| `/games admin arena setexit <nombre>` | Marcar meta de Parkour/Dropper |
| `/games admin arena addcheckpoint <nombre>` | Añadir checkpoint de Parkour |
| `/games admin arena enable|disable <nombre>` | Habilitar o deshabilitar |

Las arenas deben estar completas para admitir eventos. Los dos extremos de límites deben pertenecer al mismo mundo. Debe existir al menos un spawn por jugador mínimo del juego. Parkour y Dropper necesitan meta; Parkour también puede tener checkpoints ordenados.

### Bloques peligrosos y fallos

Puedes definir bloques peligrosos y su consecuencia:

- `none`: sin acción.
- `checkpoint`: volver al último checkpoint/inicio.
- `spawn`: regresar al spawn.
- `eliminate`: eliminar al jugador.

La arena valida sus requisitos antes de habilitarse. Arenas incompletas, sucias o en regeneración no deben utilizarse.

## Partidas, estado del jugador y recuperación

SourceGames administra el ciclo de una partida: inscripción, cuenta atrás, inicio, objetivos, finalización y regreso al lobby/destino configurado.

El proyecto conserva snapshots del estado del jugador y diarios de cambios de bloques para recuperación. Hay protección para restauración después de desconexiones o reinicios; los archivos de recuperación dañados se conservan y bloquean nuevos eventos en lugar de descartarse silenciosamente.

No borres manualmente archivos `pending*.yml`, diarios o datos de arena dañados. Haz copia y revisa la consola antes de intervenir.

## Eventos automáticos y recompensas

Los eventos pueden programarse con ventanas de inscripción, cuenta atrás e intervalos. El modo seguro inicial deja desactivados los eventos automáticos y los controles de hora/clima. Debes habilitarlos explícitamente tras configurar y validar arenas.

Vault es opcional: sin un proveedor Vault, las recompensas monetarias se omiten, mientras que puntos, objetos y comandos siguen funcionando.

Los comandos de recompensa ejecutados como consola tienen poder elevado. Úsalos solo cuando sean necesarios y revisa su contenido. El procedimiento de recuperación de recompensas pendientes está documentado como al menos una vez en el límite de un cierre abrupto; evita comandos no idempotentes cuando no toleres una repetición.

## Permisos

- `sourcegames.use`: jugadores pueden abrir el menú, entrar y consultar estadísticas (por defecto todos).
- `sourcegames.admin`: administración de arenas, eventos y configuración (por defecto OP).
- `sourcegames.bypass`: permite inscribirse aunque el cupo esté lleno, pero nunca supera el número de spawns disponible (por defecto OP).

## Archivos y carpetas

La carpeta de datos es `plugins/SourceGames/`. Incluye configuración, datos de arenas, estadísticas, logs y backups. La documentación describe recursos como:

- `config.yml`
- `games/sumo.yml`, `knockback.yml`, `boxing.yml`, `parkour.yml`, `dropper.yml`, `tntrun.yml`, `spleef.yml`, `blockparty.yml`
- `arenas.yml`
- `data/`, `logs/`, `backups/`

Haz respaldos de la carpeta del plugin y del mundo de arenas antes de migraciones, snapshots o cambios de límites.

## Producción y validación

La documentación de 1.4.4 declara que el build Java 21, validación del JAR y pruebas unitarias pasaron, pero advierte expresamente que eso no sustituye pruebas en Paper real. Los eventos automáticos vienen desactivados; antes de habilitarlos, prueba inscripción, partida, cancelación, desconexión, reinicio, recuperación del jugador y mapas, recompensas, permisos y MSPT.

Consulta [PRODUCCION.md](https://github.com/Mine-Source/Source-Games/blob/main/PRODUCCION.md) para el checklist completo. No descargues la release 1.4.2 antigua como sustituto de la candidata 1.4.4 indicada por el README.

Fuentes: [README](https://github.com/Mine-Source/Source-Games/blob/main/README.md) · [Producción](https://github.com/Mine-Source/Source-Games/blob/main/PRODUCCION.md)
