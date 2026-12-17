# SourceChat

**Sistema de chat, comunicación, canales, moderación de mensajes y funciones sociales.**

SourceChat es responsable de la comunicación pública de los jugadores. Reúne formato de chat, canales, mensajes privados, filtros, anuncios, minijuegos de chat, menciones, respuestas automáticas y correo offline.

**Versión documentada en main:** 4.1.1 · **Última Release visible consultada:** [build-1275](https://github.com/Mine-Source/Source-Chat/releases/tag/build-1275), publicada el 9 de diciembre de 2026.

- Repositorio: [Mine-Source/Source-Chat](https://github.com/Mine-Source/Source-Chat)
- Descarga: [Releases](https://github.com/Mine-Source/Source-Chat/releases)
- Documentación original: [Índice](https://github.com/Mine-Source/Source-Chat/blob/main/docs/README.md) · [Módulos](https://github.com/Mine-Source/Source-Chat/blob/main/docs/MODULOS.md) · [Configuración](https://github.com/Mine-Source/Source-Chat/blob/main/docs/CONFIGURACION.md) · [Menús y permisos](https://github.com/Mine-Source/Source-Chat/blob/main/docs/MENUS-Y-PERMISOS.md)

## Requisitos y compatibilidad

| Elemento | Estado documentado |
|---|---|
| Minecraft / servidor | Paper 1.21.11 |
| Java | 21 |
| Idiomas incluidos | Español e inglés |
| Vault | Opcional |
| PlaceholderAPI | Opcional |
| LuckPerms | Opcional |
| Discord | Opcional; webhook y bot según configuración |
| Spigot puro / Folia | No declarados como compatibles en el README actual |

SourceChat es un plugin de chat: no es un proveedor de economía, permisos, proxy ni cosméticos. Puede integrarse con SourceEconomy mediante Vault y mostrar información de SourceCosmetics, pero no se apropia de esos sistemas.

## Funciones y módulos

### 1. Chat principal y formatos

- Formatos de chat configurables por permiso.
- Formato por jugador o grupo.
- Colores y estilos MiniMessage.
- Control de flood, mensajes repetidos, mayúsculas y enlaces.
- Límites y cooldowns.
- Emojis y menciones.
- Placeholders configurables.
- Correcciones opcionales de presentación.

Los formatos pueden utilizar datos como canal, prefijo, tag, jugador, nombre visible y mensaje. Si otro plugin ya controla el formato, evita que ambos reescriban el chat simultáneamente.

### 2. Canales

Permite definir distintos espacios de comunicación:

- Canal global.
- Canales restringidos por permiso.
- Canales con formato propio.
- Canales con radio limitado.
- Canales limitados al mismo mundo.
- Atajos para cambiar o enviar directamente a un canal.
- Grupos de mundos para separar o compartir conversaciones.

Los canales restringidos requieren permisos adecuados. Sus registros y operaciones de borrado tienen controles adicionales; no otorgues acceso de lectura de canales privados a rangos generales.

### 3. Mensajería privada y privacidad

Incluye comunicación entre jugadores y herramientas de moderación como SocialSpy. Las comunicaciones privadas y los comandos sensibles tienen protecciones de redacción para que no aparezcan accidentalmente en logs generales de comandos o en registros enviados a Discord.

SocialSpy debe habilitarse únicamente para personal autorizado y siguiendo las políticas de privacidad del servidor.

### 4. Filtros y moderación automática

Los filtros se configuran en `filters/`. El catálogo incorpora controles agrupados por categorías como seguridad, clientes, publicidad, ofensas, usuario y sanciones.

Herramientas documentadas:

- `/sourcechat filter gui`: panel gráfico de filtros.
- `/sourcechat filter test <texto>`: probar un mensaje.
- `/sourcechat filter reload`: recargar filtros.
- `/sourcechat filter list`: listar módulos/reglas.
- `/sourcechat filter log`: consultar registros.

La GUI permite activar/desactivar módulos y reglas integradas o personalizadas. Las reglas avanzadas y listas de comandos siguen requiriendo YAML. Las reglas regex pueden ocasionar falsos positivos: pruébalas con mensajes legítimos y casos adversariales antes de aplicar sanciones.

### 5. Anuncios, entrada, salida y bienvenida

Son funciones diferentes:

- **Announcements:** publica anuncios programados.
- **Join/Quit:** mensajes públicos de entrada y salida.
- **MOTD:** mensaje privado de bienvenida al jugador.
- Los perfiles pueden variar por permiso y prioridad.
- Las imágenes de bienvenida pueden provenir de archivos locales o de la cabeza del jugador según el perfil.

No dejes textos ni enlaces de demostración en producción.

### 6. Minijuegos de chat

Los minijuegos se administran mediante archivos de `chatgames/` y desde el panel correspondiente. Existen configuraciones para preguntas, palabras, acertijos, trivia y otros tipos de reto. Los pesos relativos permiten ajustar la frecuencia de selección.

Comandos representativos:

- `/chatgame top`
- `/chatgame stats`
- `/chatgame start`
- `/chatgame stop`
- `/sourcechat game`

Los comandos de inicio y votación tienen permisos específicos. Revisa los comandos de recompensa antes de habilitar juegos automáticos.

### 7. Tokens contextuales

Los jugadores pueden insertar referencias contextuales en el chat, sujetas a permisos:

- `[item]`: objeto de la mano.
- `[inv]`: vista del inventario.
- `[ender]`: vista del cofre de Ender.
- `[pos]`: posición del jugador.

Los permisos documentados incluyen `sourcechat.token.item`, `.inv`, `.ender` y `.pos`.

### 8. Menciones, emojis y respuestas automáticas

- Menciones con `@Nombre`.
- Mención global con permiso separado.
- Emojis configurables mediante atajos como `:heart:`.
- Bots de respuesta privada configurables en `chat-bots.yml`.
- Coincidencias literales de tipo exacto, contiene o empieza por.
- Permiso y cooldown por respuesta.

Las respuestas automáticas no ejecutan comandos. Sustituye enlaces de ejemplo y evita respuestas que revelen información privada.

### 9. SourceMail: correo offline

SourceMail permite enviar correo a jugadores conectados o desconectados y adjuntar el objeto de la mano principal.

Comandos documentados:

| Comando | Función |
|---|---|
| `/mail inbox` | Bandeja de entrada |
| `/mail outbox` | Mensajes enviados |
| `/mail send <jugador> <asunto> | <mensaje>` | Enviar correo |
| `/mail attach <jugador> <asunto> | <mensaje>` | Enviar correo con adjunto |
| `/mail read <uuid>` | Leer mensaje |
| `/mail delete <uuid>` | Borrar mensaje |

Permisos destacados: `sourcechat.mail.use`, `sourcechat.mail.attach`, `sourcechat.mail.bypass-ignore` y `sourcechat.mail.bypass-cooldown`.

La configuración documentada incluye límites de buzón, cantidad global, longitud de mensajes, tamaño de adjunto y cooldown. Los adjuntos utilizan un flujo de transacción y recuperación para reducir el riesgo de pérdida o duplicación tras cierres abruptos. No edites `mail.yml` con el servidor encendido; prueba envío, recogida y reinicios en staging.

### 10. Integración con Discord

SourceChat documenta dos direcciones:

- **Juego → Discord:** webhook para publicar eventos o mensajes seleccionados.
- **Discord → juego:** bot que recibe mensajes de canales configurados y los conecta con canales SourceChat.

El bot necesita credenciales de Discord; la documentación recomienda guardar el token mediante la variable de entorno `SOURCECHAT_DISCORD_TOKEN`. El módulo Discord está apagado por defecto. Nunca publiques tokens ni URLs de webhook.

### 11. NameSync y presentación

El módulo de sincronización de nombres puede mantener coherentes apodos y presentación en el tab. SourceCosmetics puede suministrar prefijos, tags y otros valores, pero cada propiedad de presentación debe tener un solo plugin responsable para evitar duplicados o sobrescrituras.

## Menús, configuración y archivos

Los menús se pueden personalizar con YAML, MiniMessage, iconos, posiciones, condiciones y acciones. Las acciones de consola están desactivadas por defecto y deben habilitarse conscientemente.

Archivos y carpetas importantes:

| Ruta | Contenido |
|---|---|
| `config.yml` | Idioma, chat, canales, módulos e integraciones |
| `announcements/` | Anuncios programados |
| `channels/` | Configuración de canales |
| `chat-bots.yml` | Respuestas automáticas |
| `chatgames/` | Juegos y contenidos |
| `filters/` | Filtros, reglas y listas por idioma |
| `formats/` | Formatos |
| `lang/es.yml`, `lang/en.yml` | Traducciones |
| `menus/` | Interfaces configurables |
| `rules.yml`, `sounds.yml` | Reglas y sonidos |

## Comandos principales

| Comando | Función |
|---|---|
| `/sourcechat` | Menú principal |
| `/sourcechat admin` | Panel administrativo |
| `/sourcechat info` | Estado y versión |
| `/sourcechat reload` | Recargar configuración |
| `/sourcechat check` | Autocomprobación |
| `/sourcechat module <nombre> on|off|toggle` | Controlar módulos |
| `/sourcechat menus` | Listar menús |
| `/sourcechat menu <nombre>` | Abrir menú |
| `/channel <nombre>` / `/ch` | Cambiar canal |
| `/lang` | Cambiar idioma personal |
| `/sourcechat filter gui` | Panel de filtros |

Consulta la guía original para la lista completa de comandos y permisos.

## Integraciones

- Vault: funciones económicas opcionales.
- PlaceholderAPI: expansión de SourceChat.
- LuckPerms: gestión externa de rangos y permisos.
- Discord: webhook y bot opcionales.
- SourceCosmetics: intercambio de valores visuales; no requiere que SourceCosmetics sea dependencia obligatoria.

La integración con SourceCosmetics no transfiere la propiedad del chat: SourceChat sigue siendo el encargado del formato de chat cuando está configurado para ello.

## Seguridad y preparación para producción

- Copia `plugins/SourceChat/` antes de actualizar.
- No publiques tokens Discord ni datos privados.
- Revisa permisos de SocialSpy, logs restringidos y borrado de mensajes.
- Mantén acciones de consola desactivadas salvo necesidad real.
- Prueba filtros para reducir falsos positivos.
- Prueba SourceMail con interrupciones y recuperación en staging.
- La CI automatizada no sustituye la aceptación con jugadores e integraciones reales.

La lista de preproducción del repositorio aún documenta verificaciones que requieren un servidor de prueba real.

Fuentes:

- [README](https://github.com/Mine-Source/Source-Chat/blob/main/README.md)
- [Operación y soporte](https://github.com/Mine-Source/Source-Chat/blob/main/docs/OPERACION-Y-SOPORTE.md)
- [Checklist de preproducción](https://github.com/Mine-Source/Source-Chat/blob/main/PREPRODUCTION_CHECKLIST.md)
- [Changelog](https://github.com/Mine-Source/Source-Chat/blob/main/CHANGELOG.md)
