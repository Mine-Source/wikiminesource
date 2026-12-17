# SourceAdmin

**Suite de administración del staff, investigación de jugadores, atención de solicitudes y operación del servidor.**

SourceAdmin concentra flujos de trabajo administrativos en una GUI. Está diseñado para convivir con plugins especializados: no crea una economía, un sistema de teletransporte, un chat público ni un motor propio de sanciones.

> **Estado:** main documenta la candidata 1.1.0-rc.1, no una release estable.

- Repositorio: [Mine-Source/Source-Admin](https://github.com/Mine-Source/Source-Admin)
- Descargas: [Releases](https://github.com/Mine-Source/Source-Admin/releases) · [GitHub Actions](https://github.com/Mine-Source/Source-Admin/actions)
- Documentación: [Arquitectura](https://github.com/Mine-Source/Source-Admin/blob/main/docs/architecture.md) · [Comandos](https://github.com/Mine-Source/Source-Admin/blob/main/docs/commands.md) · [Permisos](https://github.com/Mine-Source/Source-Admin/blob/main/docs/permissions.md)

## Requisitos y estado

| Elemento | Estado documentado |
|---|---|
| Java | 21 |
| Minecraft objetivo | 1.21.11 |
| Servidores | Paper, Spigot y Purpur declarados como objetivos |
| Pruebas runtime | Paper y Spigot con pruebas de servidor; Purpur cuenta con compilación/pruebas de API documentadas |
| Datos propios | SQLite |
| Folia | No soportado |
| Versión de main | 1.1.0-rc.1, candidata de preproducción |

Las Releases visibles en el repositorio son builds anteriores; no se debe tratar la candidata `1.1.0-rc.1` como una release estable. Para evaluación, usa el artefacto del workflow correspondiente al commit que se quiera probar.

## Funciones principales

### 1. Perfil unificado del jugador

Reúne, según integraciones disponibles:

- Grupos y permisos de LuckPerms.
- Historial del proveedor de sanciones activo.
- Reportes presentados contra el jugador.
- Notas internas del staff.
- Actividad de CoreProtect cuando está instalado.
- Herramientas administrativas de jugador e inventarios online.

### 2. Investigación y casos de moderación

El sistema de casos permite:

- Abrir expedientes desde reportes.
- Asignar responsable.
- Cambiar estado.
- Añadir comentarios internos.
- Consultar ubicación y línea temporal.
- Ver actividad de CoreProtect cuando existe integración.

Los casos pertenecen a SourceAdmin; el historial de CoreProtect y las sanciones siguen perteneciendo a sus respectivos proveedores.

### 3. Herramientas de jugador

El panel incluye utilidades administrativas disponibles en el código:

- Perfil y datos del jugador.
- Inventarios de jugadores conectados.
- Cofres de Ender de jugadores conectados.
- Snapshots de inventario y restauración.
- Notas internas.
- Experiencia, efectos, velocidad, salud y daño.
- Herramientas de objetos.
- Teletransporte, traer jugadores, curar, alimentar, vuelo y gamemode.

Los inventarios desconectados no se modifican. La inspección puede ser de solo lectura; la edición requiere permiso separado.

### 4. Modo staff y privacidad

- Staff mode persistente.
- Vanish.
- Freeze.
- Staff chat.
- Lista de personal online.
- Notificaciones de staff.

El staff chat es independiente de SourceChat. SourceAdmin no necesita instalar SourceChat ni importa sus clases o comparte su base de datos.

### 5. Atención a la comunidad

- **Reportes:** jugadores envían reportes y el staff los gestiona desde Report Center.
- **HelpOP:** solicitudes y respuestas privadas entre jugador y staff.
- **Sugerencias:** propuestas de jugadores, votación y decisiones administrativas.
- **Casos:** flujo de investigación y moderación separado de la recepción inicial.

Comandos de jugador: `/report`, `/helpop` y `/suggest`.

### 6. Administración del servidor

El módulo de servidor incluye:

- Modo mantenimiento con bypass para personal autorizado.
- Whitelist.
- Gestión de operadores.
- Anuncios.
- Cuenta atrás de apagado/reinicio.
- Centro de comandos configurado.
- Navegador de reglas de juego por mundo.

La reinicialización del proceso requiere que el panel de hosting o supervisor del servidor vuelva a levantarlo; SourceAdmin no sustituye el gestor de procesos del sistema operativo.

### 7. Auditoría y diagnóstico

- Registro persistente de acciones administrativas.
- Navegador y exportación CSV.
- Diagnóstico de SQLite, JVM, módulos, integraciones y capacidades.
- Pantalla de estado de integraciones.

La auditoría ayuda a rastrear acciones del personal. No debe confundirse con un registro de chat completo.

## Integraciones

### LuckPerms

Es el adaptador completo de permisos de SourceAdmin. Permite gestionar mediante su API:

- Usuarios y grupos.
- Nodos de permiso.
- Herencia.
- Contextos y nodos temporales donde el adaptador lo soporta.
- Creación, renombrado y eliminación de grupos con comprobaciones de referencias.
- Peso, nombre visible y metadatos.
- Prefijos y sufijos.
- Tracks y promoción/democión.

SourceAdmin vuelve a comprobar permisos al abrir menús y también en cada clic, confirmación y ejecución.

### UltraPermissions

Cuando está instalado, SourceAdmin puede ofrecer un acceso directo a la GUI nativa `/uperms`. Esto no es un adaptador de escritura completo ni autoriza a SourceAdmin a modificar la base de datos de UltraPermissions. La autorización SuperAdmin se controla en UltraPermissions.

### CoreProtect

- Requiere CoreProtect 25.0+ y API v13.
- Solo lectura y consultas asíncronas.
- Muestra hasta 100 eventos de los últimos 30 días según las categorías soportadas.
- No expone historial de chat o comandos.
- No ofrece rollback ni restore desde SourceAdmin.

### Proveedores de sanciones

SourceAdmin no mantiene un sistema de sanciones propio. Los proveedores conservan persistencia, enforcement, duración, expiración, exenciones y sus comandos:

| Proveedor | Integración documentada | Precaución |
|---|---|---|
| LiteBans | Adaptador API y comandos namespaced; versión exacta se acepta manualmente | LiteBans 2.19.0 figura pendiente de prueba real en la documentación CI cuando falta el JAR privado |
| AdvancedBan | Versión fijada 2.3.0 | Aceptación exacta y staging |
| LibertyBans | API pública 1.1.4 | Aceptación exacta y staging |

Solo se habilita un proveedor conocido a la vez. La versión exacta debe aceptarse en `punishments.yml`; actualizar el proveedor invalida esa aceptación. Si el proveedor es ambiguo, incompatible o falla, SourceAdmin desactiva la interfaz de sanciones sin apagar reportes, staff ni auditoría.

SourceAdmin no registra los comandos globales `/ban`, `/mute`, `/kick` o `/warn`; pertenecen al proveedor.

### Discord

La integración es de **webhook saliente** y está desactivada por defecto. Puede notificar sanciones, reportes, HelpOP, sugerencias y staff chat cuando se habilita cada evento.

Medidas documentadas:

- Solo acepta URLs HTTPS de endpoints oficiales de webhook de `discord.com`.
- No sigue redirecciones ni permite hosts/rutas arbitrarios.
- Oculta la URL en logs y desactiva menciones automáticas de Discord.
- Usa cola limitada y operaciones asíncronas.
- La entrega es best-effort; la base local es la autoridad si Discord no está disponible.

No incluye un bot de Discord, comandos interactivos ni panel web.

## Comandos principales

| Comando | Función |
|---|---|
| `/admin` o `/sourceadmin` | Menú principal |
| `/admin player <jugador>` | Perfil y herramientas del jugador |
| `/admin reports` | Centro de reportes |
| `/admin helpop` | Centro HelpOP |
| `/admin suggestions` | Centro de sugerencias |
| `/admin staff` | Lista del staff |
| `/admin staffmode` | Entrar/salir del modo staff |
| `/admin tools` | Herramientas administrativas |
| `/admin server` | Ajustes y operaciones del servidor |
| `/admin permissions` | Gestor LuckPerms |
| `/admin logs` | Registros de auditoría |
| `/admin modules` | Estado de módulos e integraciones |
| `/admin reload` | Recargar configuración |
| `/report`, `/helpop`, `/suggest` | Flujos de jugador |
| `/freeze`, `/vanish`, `/staffchat` | Herramientas de staff |
| `/invsee`, `/endersee` | Inspeccionar inventarios online |

Consulta la [referencia exacta de comandos](https://github.com/Mine-Source/Source-Admin/blob/main/docs/commands.md).

## Permisos y archivos

Los permisos administrativos son granulares. Por ejemplo:

- `sourceadmin.player.view`, `sourceadmin.player.inventory`, `sourceadmin.player.inventory.edit`.
- `sourceadmin.report.manage`, `sourceadmin.helpop.manage`, `sourceadmin.suggest.manage`.
- `sourceadmin.staff.mode`, `sourceadmin.staff.chat`, `sourceadmin.staff.vanish`, `sourceadmin.staff.freeze`.
- `sourceadmin.server.maintenance`, `sourceadmin.server.restart`, `sourceadmin.server.operators`.
- `sourceadmin.permissions.manage`, `sourceadmin.permissions.escalate`.
- `sourceadmin.logs.view`, `sourceadmin.logs.export`.

`sourceadmin.admin` no otorga automáticamente los permisos de autoedición ni escalación de privilegios. Los permisos se revalidan al ejecutar acciones.

Archivos destacados:

| Archivo | Uso |
|---|---|
| `config.yml` | Idioma y ajustes generales |
| `modules.yml` | Módulos activos |
| `integrations.yml` | Detección y activación de integraciones |
| `database.yml` | SQLite y respaldos |
| `menus.yml`, `menu-icons.yml` | Apariencia y distribución de GUI |
| `tools.yml` | Límites de herramientas y snapshots |
| `punishments.yml` | Ajustes de interfaz de proveedor |
| `staff.yml` | Modo staff y chat del personal |
| `reports.yml`, `helpop.yml`, `suggestions.yml` | Atención a jugadores |
| `server.yml` | Operación y reglas del servidor |
| `discord.yml` | Webhooks salientes |
| `lang/es_ES.yml`, `lang/en_US.yml` | Textos |

Los datos propios se guardan en SQLite con WAL, respaldos, exportaciones y un estado de mantenimiento.

## Límites expresos

- No tiene economía, Vault money ni tienda.
- No gestiona warps, homes, RTP ni spawn.
- No es dueño del chat público ni de los cosméticos.
- No gestiona arenas ni minijuegos.
- No implementa un sistema nativo de bans/mutes.
- No ofrece MySQL/MariaDB, panel web, profiling ni carga/descarga de mundos.
- No modifica inventarios de jugadores desconectados.
- No ofrece rollback de CoreProtect.

## Preparación para producción

El README marca 1.1.0-rc.1 como preproducción. Las pruebas automatizadas, smoke tests e integraciones simuladas no equivalen a aceptación de los JAR oficiales de terceros ni a una prueba prolongada con personal real.

Antes de habilitar sanciones, valida el proveedor exacto en staging. Completa también permisos efectivos, GUI, recuperación de inventarios y flujos de mantenimiento. La auditoría de Universe al 16 de diciembre de 2026 no marcaba SourceAdmin como certificado bajo el estándar completo.

Fuentes:

- [Checklist de preproducción](https://github.com/Mine-Source/Source-Admin/blob/main/docs/preproduction-checklist.md)
- [Garantía de integraciones](https://github.com/Mine-Source/Source-Admin/blob/main/docs/integration-assurance.md)
- [Proveedores de sanciones](https://github.com/Mine-Source/Source-Admin/blob/main/docs/punishment-providers.md)
- [Arquitectura](https://github.com/Mine-Source/Source-Admin/blob/main/docs/architecture.md)
