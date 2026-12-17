# SourceWarp

**Sistema de navegación y teletransporte: warps, homes, TPA, RTP, spawn y portales.**

SourceWarp centraliza el movimiento de jugadores mediante menús y comandos. Incluye herramientas para el staff y un sistema de warps creados por jugadores con valoración y favoritos.

**Última Release publicada consultada:** [v1.0.84](https://github.com/Mine-Source/Source-Warp/releases/tag/v1.0.84), 16 de diciembre de 2026. El `pom.xml` de main todavía muestra 1.0.0; consulta la etiqueta de Release para identificar el JAR publicado.

- Repositorio: [Mine-Source/Source-Warp](https://github.com/Mine-Source/Source-Warp)
- Descargas: [Releases](https://github.com/Mine-Source/Source-Warp/releases)
- Guía original: [README completo](https://github.com/Mine-Source/Source-Warp/blob/main/README.md)

## Requisitos y compatibilidad

| Elemento | Estado documentado |
|---|---|
| Servidor | Paper 1.21 o superior |
| Java | 21 |
| Vault | Opcional para costes y tarifas |
| PlaceholderAPI | Opcional |
| Multiverse-Core | Opcional |
| WorldGuard | Opcional |
| WorldEdit / FAWE | Opcional |
| Spigot puro / Bukkit | No soportados según el README |
| Base de datos | SQLite local |
| MySQL / MariaDB | No soportados |
| Base de datos compartida entre servidores | No soportada |

SourceWarp es un proyecto Paper; no debe instalarse en Spigot puro basándose solo en que otros plugins de Mine-Source tengan matrices Spigot.

## Funciones principales

### 1. Menú principal

`/sw` o `/sourcewarp` abre un centro visual para acceder a warps, homes, TPA, RTP, spawn y preferencias.

### 2. Warps del servidor

Lugares oficiales del servidor para tienda, ciudades, minijuegos, zonas y otros destinos.

- `/warps`: ver menú de warps.
- `/warp <nombre>`: viajar.
- `/setwarp <nombre>`: crear.
- `/delwarp <nombre>`: borrar.
- `/warpedit <warp> <propiedad> <valor>`: editar propiedades.

El modo de llegada segura puede evitar puntos inseguros. El ajuste especial `insecure` permite a un administrador definir destinos exactos para escenarios específicos; utilízalo con cuidado.

### 3. Warps de jugadores (PlayerWarps)

Los jugadores pueden crear lugares como tiendas, granjas, casas y parkours, con:

- Nombre y descripción.
- Categoría e icono.
- Precio de entrada opcional.
- Visitas.
- Valoración de 1 a 5 estrellas.
- Favoritos.
- Búsqueda y filtros.
- Gestión y reubicación.

Comandos representativos:

| Comando | Función |
|---|---|
| `/pwarp` | Explorar warps |
| `/pwarp search <texto>` | Buscar |
| `/pwarp go <nombre>` | Viajar |
| `/pwarp info <nombre>` | Detalles |
| `/pwarp rate <nombre> <1-5>` | Valorar tras visitar |
| `/pwarp favorite <nombre>` | Favorito |
| `/pwarp create <nombre>` | Crear |
| `/pwarp manage <nombre>` | Gestionar |
| `/pwarp rename <nombre> <nuevo>` | Renombrar |
| `/pwarp describe <nombre> <texto>` | Describir |
| `/pwarp price <nombre> <cantidad>` | Precio de entrada |
| `/pwarp category <nombre> <categoría>` | Categoría |
| `/pwarp relocate <nombre>` | Mover |
| `/pwarp delete <nombre>` | Borrar |

El ranking de destacados combina valoración y uso reciente dentro de una ventana de siete días; la configuración predeterminada documentada asigna 55% al rating y 45% a visitas recientes. El objetivo es que una nota aislada no domine el ranking.

### 4. Homes

- `/sethome <nombre>`: crear casa.
- `/home <nombre>`: viajar.
- `/homes`: menú de casas.
- `/delhome <nombre>`: borrar.
- `/renamehome <viejo> <nuevo>`: renombrar.

El límite inicial documentado es de tres casas; los permisos pueden elevarlo.

### 5. TPA y solicitudes entre jugadores

- `/tpa <jugador>`: solicitar ir hacia otro jugador.
- `/tpahere <jugador>`: pedir que venga.
- `/tpaccept` y `/tpdeny`: aceptar o rechazar.
- `/tpacancel`: cancelar solicitud.
- `/tptoggle`: dejar de recibir solicitudes.
- `/tpignore <jugador>`: ignorar a un jugador.

Las solicitudes caducan por tiempo configurado; la guía da 60 segundos como valor predeterminado. El plugin puede restringir TPA entre mundos y destinos inseguros.

### 6. RTP (Random Teleport)

`/rtp` busca un destino aleatorio que cumpla las reglas de seguridad configuradas. Puede definir:

- Mundos habilitados.
- Radio mínimo y máximo.
- Centro de búsqueda.
- Biomas bloqueados.
- Coste y límite diario.
- Ajustes distintos por mundo.

El Nether puede tener valores propios. Comprueba los nombres exactos de los mundos en `teleport.yml`.

### 7. Spawn por alcance

- Spawn global.
- Spawn por mundo.
- Spawn por grupo de permisos.
- Opciones de spawn al entrar, primera conexión o reaparecer.

Comandos: `/spawn`, `/setspawn` y `/setspawn gui`.

### 8. Back y Top

- `/back`: volver al lugar anterior y consultar posiciones guardadas.
- El retorno al punto de muerte depende de su permiso/configuración.
- `/top`: subir al bloque más alto sobre la posición actual.

### 9. Portales configurables

Los portales son regiones rectangulares creadas con una varita de selección o una selección de WorldEdit. Pueden:

- Teletransportar a un warp, spawn, posición u otro destino configurado.
- Actuar sin teletransporte y ejecutar efectos/acciones.
- Tener permiso, coste y cooldown.
- Mostrar partículas y sonidos en bordes o dentro de la región.
- Rellenar la zona con materiales de portal, agua, lava o telaraña según los tipos admitidos.
- Ejecutar comandos con modos PLAYER, MESSAGE, CONSOLE y OP.

Comandos representativos:

- `/portal wand`
- `/portal create <nombre>`
- `/portal list`, `/portal info <nombre>`, `/portal show <nombre>`
- `/portal toggle <nombre>`, `/portal delete <nombre> [keep]`
- `/portal region <nombre> [wg <región>]`
- `/portal fill <nombre> <tipo>`
- `/portal cmd <nombre> ...`

**Advertencia de seguridad:** las acciones de consola y OP necesitan permisos separados y opciones explícitas. OP está desactivado por defecto. Se bloquean comandos administrativos peligrosos, hay límites de comandos/caracteres y se registran ejecuciones. Mantén esas capacidades desactivadas salvo que entiendas sus consecuencias.

## Warmup, seguridad y poka-yoke

- Cuenta atrás antes de viajar.
- El movimiento, daño o ataque pueden cancelar el viaje durante la cuenta atrás.
- Búsqueda de destino seguro.
- Cooldowns y costes opcionales.
- Una solicitud de teletransporte activa por jugador.
- Doble confirmación para operaciones destructivas.
- Confirmación del precio antes de cobrar viajes pagados.
- Validación de nombres, duplicados, precios y rangos RTP.
- Texto introducido por jugadores no se interpreta como MiniMessage ni como comandos.

## Comandos de staff

- `/tp`, `/tphere`, `/tpall`.
- `/swadmin`: panel con PlayerWarps, homes, actividad, límites, categorías, estadísticas, base de datos y plugins detectados.
- `/sw reload`: recargar ajustes compatibles.

## Integraciones

| Plugin | Uso |
|---|---|
| Vault + proveedor económico | Costes de viaje, precios y tarifas |
| PlaceholderAPI | Datos de SourceWarp para tab, scoreboards y hologramas |
| Multiverse-Core | Carga de mundos destino |
| WorldGuard | Respetar regiones y usar regiones en portales |
| WorldEdit / FAWE | Selección de regiones |
| EssentialsX / CMI | Puede compartir comandos; revisa quién debe ser dueño de homes/warps/spawn/TPA |

La configuración de conflictos de comando de SourceWarp usa `takeover`, `warn` u `off`. Evita que dos plugins controlen el mismo comando o sistema.

## Permisos

- `sourcewarp.use`: funciones normales.
- `sourcewarp.warp.create`, `.delete`, `.edit`.
- `sourcewarp.spawn.set`, `sourcewarp.top.use`, `sourcewarp.back.death`.
- `sourcewarp.admin`: administración.
- `sourcewarp.bypass.cooldown`, `.cost`, `.warmup`, `.safety`.
- `sourcewarp.playerwarp.unlimited`, `sourcewarp.home.unlimited`.
- `sourcewarp.portal.admin` y permisos de comandos de portal: conceder explícitamente.
- `sourcewarp.portal.commands.console` y `sourcewarp.portal.commands.op`: especialmente sensibles.
- `sourcewarp.playerwarp.free`, `sourcewarp.tpa.bypass`, bypass de límite/region/spam/world.

Los límites por rango utilizan nodos como `sourcewarp.limit.playerwarps.10`, `sourcewarp.limit.homes.5` y `sourcewarp.rtp.limit.3`.

## Configuración y almacenamiento

Carpeta `plugins/SourceWarp/`:

- `config.yml`: idioma, comandos e integraciones.
- `teleport.yml`: TPA, RTP, spawn, portales y comportamiento de teletransporte.
- `economy.yml`: costes y tarifas.
- `categories.yml`: categorías PlayerWarps.
- `languages/es.yml`, `en.yml`: textos.
- `menus/`: menús configurables.
- `database/sourcewarp.db`: SQLite local.

No hay MySQL/MariaDB ni base de datos compartida. Las migraciones SQLite se aplican al arrancar. El antiguo backend MySQL no se migra automáticamente; conserva y exporta los datos externamente si proceden de una instalación antigua.

## Límites

- Paper, no Spigot puro.
- SQLite local de una instancia.
- Las integraciones opcionales deben instalarse y configurarse aparte.
- Los comandos de consola/OP en portales son una superficie de alto riesgo; no habilitarlos a jugadores.
- Separa los portales de SourceWarp de las regiones de Multiverse-Portals u otros sistemas.

Fuentes: [README](https://github.com/Mine-Source/Source-Warp/blob/main/README.md) · [Releases](https://github.com/Mine-Source/Source-Warp/releases)
