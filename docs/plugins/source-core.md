# SourceCore

**Utilidades modulares, herramientas generales, protección operativa y diagnóstico de rendimiento.**

SourceCore reúne funciones comunes para administrar un servidor Minecraft. Su objetivo no es sustituir cada plugin especializado, sino cubrir herramientas generales en un solo panel modular.

<badge color="success">Última Release estable consultada: v1.0.11</badge>

- Repositorio: [Mine-Source/Source-Core](https://github.com/Mine-Source/Source-Core)
- Descarga: [SourceCore v1.0.11](https://github.com/Mine-Source/Source-Core/releases/tag/v1.0.11)
- Documentación original: [README](https://github.com/Mine-Source/Source-Core/blob/main/README.md) · [Módulos](https://github.com/Mine-Source/Source-Core/blob/main/docs/MODULES.md) · [Configuración](https://github.com/Mine-Source/Source-Core/blob/main/docs/CONFIGURATION.md)

## Requisitos y compatibilidad

| Elemento | Requisito documentado |
|---|---|
| Java | 21 |
| Minecraft / servidor | 1.21.11 |
| Plataformas objetivo | Paper, Spigot y Purpur |
| PlaceholderAPI | Opcional |
| spark | Opcional y recomendado para perfilar problemas |
| Persistencia | SQLite integrado |
| Folia | No soportado |
| Bukkit puro | No forma parte de la compatibilidad declarada |

El README del proyecto informa que su CI compila contra Spigot y realiza smoke tests en Paper, Spigot y Purpur 1.21.11; Paper también ha tenido pruebas ARM64. Eso no sustituye una prueba prolongada de carga ni aceptación con jugadores reales.

**Nota de versión:** la Release v1.0.11 del 16 de diciembre de 2026 es posterior a la versión 1.0.10 todavía indicada en el bloque de estado del README. Para descargar, utiliza la Release etiquetada y revisa sus notas.

## Qué incluye

### 1. Utilidades de jugador

Incluye herramientas como:

- Estaciones virtuales: mesa de crafteo, yunque, afiladora, telar, cortapiedras, cartografía, herrería y encantamientos.
- Cofre de Ender, sombrero, reparar objetos y completar stacks.
- Curar, alimentar, volar, velocidad, invulnerabilidad y apagar fuego.
- Comandos personales para información, preferencias y ayuda.

Comandos representativos: `/craft`, `/anvil`, `/grindstone`, `/loom`, `/stonecutter`, `/cartography`, `/smithing`, `/enchanting`, `/heal`, `/feed`, `/fly`, `/speed`, `/repair`, `/more`, `/hat` y `/enderchest`.

### 2. Información y consulta de jugadores

- Ping.
- Última conexión.
- Tiempo de juego.
- Jugadores cercanos.
- Lista de jugadores.
- Perfil/resumen `whois`.

La información sensible, como IP y ubicación, tiene permisos específicos. No concedas esas capacidades a rangos públicos.

Comandos representativos: `/ping`, `/seen`, `/playtime`, `/near`, `/list` y `/whois`.

### 3. Preferencias personales

Los jugadores pueden configurar opciones personales permitidas por el servidor:

- Hora y clima personales.
- Visibilidad de otros jugadores.
- Idioma.
- Preferencias disponibles desde `/preferences`.

Estas opciones no modifican el clima u hora global para el resto del servidor.

### 4. AFK e interacciones

- Detección configurable de inactividad.
- Umbral e intervalo de comprobación.
- Exclusiones para modos de juego o situaciones configuradas.
- Indicador visual en tab.
- Sentarse en superficies compatibles, con ajustes por mundo y materiales.

Comandos relacionados: `/afk`, `/sit` y `/preferences`.

### 5. Utilidades del servidor

- Información del servidor y de los mundos.
- Consulta de reglas.
- Guía visual para jugadores.
- Gestión del idioma.
- Paneles administrativos y diagnóstico.

### 6. SourcePerformance

Proporciona panel de rendimiento, alertas y análisis:

- Muestras de TPS y MSPT.
- Memoria, GC y datos de CPU según disponibilidad.
- Diagnóstico de chunks y entidades.
- Alertas operativas.
- Recomendaciones y datos para investigar acumulaciones.

No identifica automáticamente la causa de todo el lag. Para atribuir consumo a plugins, tareas o eventos, utiliza un perfilador como spark y compara mediciones reales.

Comandos representativos: `/sourcecore performance`, `/sourcecore diagnose`, `/sourcecore entities`, `/sourcecore chunks` y `/sourcecore alerts`.

### 7. EntityLimiter

Controla determinadas apariciones de entidades mediante límites configurables por:

- Categoría o tipo concreto.
- Chunk.
- Radio.
- Mundo.

Por defecto se concentra en apariciones naturales (`NATURAL`). No asumas que limita automáticamente spawners, crianza, huevos, comandos o raids. El recuento por radio utiliza chunks que intersectan el área y puede sobrecontar entidades en bordes.

### 8. ItemStacking

Fusiona objetos compatibles que están en el suelo. Protege objetos con metadatos, etiquetas o estados especiales que no deberían mezclarse. Revisa las listas permitidas y bloqueadas con los objetos personalizados del servidor antes de activar reglas amplias.

### 9. RedstoneLimiter

Tiene dos modos:

- **ALERT:** observa y avisa, sin cancelar activaciones por superar el umbral.
- **LIMIT:** aplica límites y puede cancelar activaciones.

La recomendación del proyecto es empezar en ALERT y medir el comportamiento de granjas y mecanismos legítimos antes de utilizar LIMIT.

### 10. BlockLimiter

Permite limitar materiales por chunk/área. Está **desactivado por defecto**. Algunas búsquedas de caché pueden inspeccionar chunks cargados de forma síncrona; actívalo solo cuando exista una necesidad clara y mide MSPT.

### 11. Cleanup

Sistema de limpieza **manual** con vista previa y confirmación. Permite revisar las entidades candidatas y las que están protegidas antes de eliminar. No es una tarea automática de limpieza del mundo.

Flujo representativo:

```text
/sourcecore cleanup preview
/sourcecore cleanup confirm
```

No confirmes si la vista previa incluye entidades que el servidor necesita conservar.

### 12. Protection

Incluye límites de tasa y validaciones para determinados casos de interacciones, clics de inventario, drops, comandos, colocaciones y objetos/perlas.

No es un anticheat: no analiza todos los paquetes de red ni detecta todos los clientes modificados. Para detección de trampas, el proyecto específico es SourceAnticheatVolt.

## Panel, configuración y operación

- `/sourcecore setup`: asistente inicial.
- `/sourcecore`: panel principal.
- `/sourcecore modules`: estado y gestión de módulos.
- `/sourcecore settings`: configuración.
- `/sourcecore reload`: recargar los ajustes compatibles.
- `/sourcecore diagnose`: diagnóstico.

La GUI permite activar módulos, ajustar valores, listas, perfiles, límites, idioma y respaldos. Los cambios quedan pendientes hasta guardarlos; el plugin valida los valores y crea copia de seguridad. Los ajustes que requieren reinicio no se aplican completamente en caliente.

Archivos principales:

| Archivo | Uso |
|---|---|
| `config.yml` | Idioma, utilidades, preferencias, AFK, mensajes y protección |
| `modules.yml` | Activación de módulos |
| `menus.yml` | Diseño de los menús |
| `performance.yml` | Monitor, alertas, análisis y limpieza |
| `limits.yml` | Entidades, objetos, redstone y bloques |
| `storage.yml` | SQLite; los cambios requieren reinicio |
| `lang/es_ES.yml`, `lang/en_US.yml` | Idiomas |

## Permisos

Los nodos principales incluyen:

- `sourcecore.use`: acceso a ayuda e información.
- `sourcecore.player`: utilidades de bajo riesgo.
- `sourcecore.admin`: grupo administrativo con permisos hijos.
- `sourcecore.setup`, `sourcecore.reload`, `sourcecore.modules`.
- `sourcecore.performance`, `sourcecore.optimize`, `sourcecore.diagnose`, `sourcecore.cleanup`, `sourcecore.alerts`.
- `sourcecore.whois.ip`, `sourcecore.whois.location` y `sourcecore.world.seed` para información sensible.

Consulta el [descriptor de permisos](https://github.com/Mine-Source/Source-Core/blob/main/src/main/resources/plugin.yml) y la [guía administrativa](https://github.com/Mine-Source/Source-Core/blob/main/docs/ADMINISTRATION.md) antes de crear grupos.

## Almacenamiento y límites

SourceCore utiliza SQLite integrado y no requiere instalar un motor SQL externo. La base de datos y los archivos de configuración permanecen locales al servidor.

- No lo presentes como anticheat.
- No prometas eliminación automática del lag.
- BlockLimiter está desactivado por defecto.
- Cleanup requiere vista previa y confirmación.
- No habilites limitadores agresivos sin medir sus efectos.

## Validación y preparación para producción

El repositorio indica pruebas automatizadas y smoke tests de plataforma, pero también advierte que faltan aceptación con jugadores reales y benchmarks prolongados. La auditoría común de MineSource Universe identifica cobertura GUI pendiente y exige cerrar el inventario de acciones antes de una certificación completa.

Consulta:

- [Plan de pruebas de preproducción](https://github.com/Mine-Source/Source-Core/blob/main/PREPRODUCTION-TEST-PLAN.md)
- [Troubleshooting](https://github.com/Mine-Source/Source-Core/blob/main/docs/TROUBLESHOOTING.md)
- [Releases](https://github.com/Mine-Source/Source-Core/releases)
