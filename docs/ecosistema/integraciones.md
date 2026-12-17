# Integraciones entre plugins y servicios externos

Las integraciones permiten que un plugin use servicios de otro sin apropiarse de sus datos. La mayoría son opcionales y deben comprobarse en la versión concreta instalada.

## Matriz de integraciones

| Servicio o plugin | Consumidores documentados | Para qué sirve |
|---|---|---|
| Vault | SourceEconomy, SourceChat, SourceWarp, SourceCosmetics y SourceGames | Puente de economía para pagos, costes o recompensas |
| PlaceholderAPI | SourceCore, SourceEconomy, SourceChat, SourceWarp, SourceCosmetics, SourceGames y SourceAdmin | Exponer valores para chat, tab, scoreboards y otros formatos |
| LuckPerms | SourceAdmin; también se usa como gestor externo de permisos en el ecosistema | Usuarios, grupos, herencia, nodos y tracks |
| Discord | SourceChat y SourceAdmin | Webhooks o bot de chat según el plugin |
| WorldEdit / FAWE | SourceWarp | Usar selecciones al crear regiones de portales |
| WorldGuard | SourceWarp y adaptador opcional de SourceAnticheatVolt | Respetar regiones, importar selección o consultar integración |
| Multiverse-Core | SourceWarp | Cargar mundos de destino cuando hace falta |
| CoreProtect | SourceAdmin | Historial de actividad de solo lectura mediante API v13 |
| LiteBans | SourceAdmin y una integración opcional de SourceAnticheatVolt | Proveedor especializado de sanciones |
| AdvancedBan | SourceAdmin y una integración opcional de SourceAnticheatVolt | Proveedor especializado de sanciones |
| LibertyBans | SourceAdmin | Proveedor especializado de sanciones |
| ViaVersion | SourceAnticheatVolt | Adaptación/compatibilidad de protocolo según integración instalada |
| Velocity | SourceAnticheatVolt | Componente proxy complementario |

La presencia de una fila no significa que la integración esté activada en tu servidor ni que cualquier versión externa sea compatible. Revisa las versiones aceptadas en la ficha del plugin.

## Vault y economía

Vault no crea una economía por sí solo: actúa como puente hacia un proveedor instalado.

- SourceEconomy puede registrar un proveedor Vault y mantiene prioridad NORMAL por defecto.
- SourceChat puede usar Vault para funciones económicas opcionales.
- SourceWarp utiliza Vault para costes de teletransporte, tarifas de creación y precios de warps.
- SourceCosmetics admite Vault, monedas internas o un puente personalizado mediante placeholder y comando.
- SourceGames puede entregar recompensas monetarias cuando detecta un proveedor Vault.

No configures varios proveedores con prioridad forzada sin decidir cuál debe ser la economía principal. En SourceEconomy, `vault.force-priority: true` puede hacer que SourceEconomy reemplace proveedores competidores.

## PlaceholderAPI

PlaceholderAPI expone datos del plugin para que otros sistemas los muestren. No sustituye una API de mutación y no concede permisos.

Ejemplos documentados:

- SourceChat: expansión `sourcechat`.
- SourceEconomy: expansión `economycore`.
- SourceWarp: `%sourcewarp_...%`.
- SourceCosmetics: `%sourcecosmetics_prefix%`, `%sourcecosmetics_tag%`, `%sourcecosmetics_chatcolor%` y más.
- SourceGames: estadísticas y datos de partidas mediante placeholders descritos en su README.

Instala PlaceholderAPI solo cuando otro plugin realmente necesite resolver variables.

## Permisos

LuckPerms es el adaptador completo de administración de permisos de SourceAdmin. Otros sistemas pueden funcionar como gestores de permisos Bukkit, pero eso no los convierte automáticamente en adaptadores administrables desde la GUI.

UltraPermissions tiene una integración de acceso a su propia GUI nativa en SourceAdmin; no es un adaptador que permita a SourceAdmin modificar su base de datos.

## Discord

SourceChat documenta dos direcciones de integración: juego a Discord mediante webhook y Discord a juego mediante un bot configurado. SourceAdmin solo ofrece webhooks salientes. Son sistemas diferentes; usa canales privados y no compartas tokens ni URLs de webhook.

## WorldGuard, WorldEdit y Multiverse

SourceWarp usa WorldGuard para respetar regiones protegidas y puede importar una región como portal; WorldEdit/FAWE permite utilizar selecciones. Multiverse-Core ayuda a cargar mundos de destino.

Separa regiones de portales cuando utilices simultáneamente sistemas de portales de terceros. Evita que dos plugins controlen la misma zona.

## Proveedores de sanciones

SourceAdmin delega las sanciones a LiteBans, AdvancedBan o LibertyBans. Solo se admite un proveedor conocido activo a la vez y se exige aceptar manualmente la versión exacta probada. SourceAdmin no mantiene un motor nativo de sanciones.

La compatibilidad con cada JAR externo debe verificarse en staging. En particular, el repositorio documenta LiteBans 2.19.0 como pendiente de prueba real cuando falta el asset privado de CI; no debes interpretar el adaptador como certificación automática de esa versión.

## Seguridad de integraciones

- Nunca subas tokens o secretos a GitHub.
- No habilites comandos de consola desde menús o portales sin revisar cada acción.
- No otorgues permisos de administración o bypass a rangos públicos.
- Fija la versión de cada dependencia externa y prueba su actualización.
- Ante un proveedor ausente, incompatible o ambiguo, desactiva solo la integración afectada; no inventes compatibilidad.
