# SourceCosmetics

**Tienda y colección de cosméticos para personalizar la apariencia y presentación de los jugadores.**

SourceCosmetics es independiente del plugin de chat. Guarda las compras y el equipamiento de los jugadores, y publica los cosméticos mediante placeholders y metadatos para que SourceChat u otro sistema pueda mostrarlos.

**Versión documentada:** 1.0.0 · **Última Release visible consultada:** [build-203](https://github.com/Mine-Source/Source-Cosmetics/releases/tag/build-203), con JAR 1.0.0.

- Repositorio: [Mine-Source/Source-Cosmetics](https://github.com/Mine-Source/Source-Cosmetics)
- Descargas: [Releases](https://github.com/Mine-Source/Source-Cosmetics/releases)
- Guía original: [README — guía completa](https://github.com/Mine-Source/Source-Cosmetics/blob/main/README.md)

## Requisitos y compatibilidad

| Elemento | Estado documentado |
|---|---|
| Servidor | Paper 1.21.11 como mínimo |
| Java | 21 |
| Premium y no premium | Compatibilidad declarada |
| PlaceholderAPI | Opcional |
| Vault | Opcional |
| Plugin de chat | Cualquiera; no es dependencia obligatoria |
| SourceChat | Integración opcional, ambos independientes |

La ficha de proyecto documenta Paper. No asumas compatibilidad Spigot/Folia sin evidencia en una matriz específica.

## Los 10 tipos de cosméticos

Los catálogos viven en `plugins/SourceCosmetics/cosmetics/`.

| Tipo | Qué cambia |
|---|---|
| `prefix` | Diseño visual del rango real del servidor |
| `tag` | Etiqueta decorativa junto al nombre |
| `namecolor` | Color o degradado del nombre |
| `chatcolor` | Color o degradado de los mensajes |
| `joinmsg` | Mensaje de entrada |
| `quitmsg` | Mensaje de salida |
| `jointitle` | Título y subtítulo al entrar |
| `particle` | Partículas alrededor del jugador |
| `arrowtrail` | Estelas de flechas/proyectiles compatibles |
| `glow` | Efecto glow integrado |

La instalación inicial documenta un catálogo de ejemplo de 1.129 cosméticos, que combina paquete base y diseños decorativos adicionales. Los prefijos deben representar rangos reales del servidor: no inventes roles ficticios si quieres que el tab y la jerarquía coincidan con LuckPerms.

Cada cosmético puede incluir nombre, valor MiniMessage, precio, icono, rareza, permiso y estado enabled. El formato de valor se limita a presentación visual: no puede ejecutar comandos ni abrir enlaces.

## Tienda y colección

- `/cosmetics` abre la tienda (aliases `/shop`, `/tienda`).
- Los jugadores exploran categorías y equipan cosméticos disponibles.
- Auto-equip opcional tras compra.
- Rarezas common, rare, epic y legendary.
- Permisos por cosmético para limitar visibilidad/uso.
- Límite global de unidades por cosmético y circulación.
- Leaderboard con ranking global y filtros por tipo.
- Wardrobe con tres conjuntos guardados.
- Scarcity Scout: muestra circulación y seriales emitidos.
- Catálogo unificado con preview, precio y rareza.

Un permiso no convierte automáticamente un cosmético en gratuito; el precio sigue aplicándose salvo que sea cero.

## Monedas y pagos

La opción `currency.type` permite:

| Valor | Comportamiento |
|---|---|
| `auto` | Vault si existe proveedor económico; de lo contrario, monedas internas |
| `vault` | Economía registrada a través de Vault |
| `internal` | Monedas propias de SourceCosmetics |
| `command` | Saldo leído por placeholder y retirada ejecutada por comando configurado |

Para `internal`, el administrador tiene comandos `/scosmetics coins give|take|set|balance`. Para `command`, se debe configurar un placeholder de saldo y un comando de consola de retirada.

El plugin verifica que el saldo disminuyó antes de entregar el cosmético. Si el comando está mal configurado y no se detecta el descuento, no debería entregar el artículo. Un comando de depósito puede utilizarse para intentar revertir una retirada incorrecta, pero debe configurarse y probarse.

## Integración con el chat y tab

SourceCosmetics publica la apariencia equipada de tres formas:

1. **PlaceholderAPI:** valores para formatos de otros plugins.
2. **Metadatos Bukkit del jugador:** contrato de lectura para integraciones.
3. **Comandos on-change:** notificaciones configuradas al cambiar equipamiento.

Con SourceChat instalado, las opciones `auto` permiten que SourceChat se encargue de la presentación compartida en lugar de duplicarla. Con otro plugin de chat puedes insertar los placeholders. Si no existe plugin de chat, puede habilitarse el formato propio.

La regla importante es que un solo plugin debe controlar cada propiedad de presentación. Si otro plugin gestiona el tab, desactiva el tab propio y usa placeholders en el plugin responsable.

### Placeholders

Algunos valores documentados:

- `%sourcecosmetics_prefix%`
- `%sourcecosmetics_tag%`
- `%sourcecosmetics_namecolor%`
- `%sourcecosmetics_chatcolor%`
- `%sourcecosmetics_joinmsg%`
- `%sourcecosmetics_quitmsg%`
- `%sourcecosmetics_coins%`
- `%sourcecosmetics_owned%`
- `%sourcecosmetics_equipped%`

También existen variantes `_mini`, `_plain`, `_id` y `_name` para tipos soportados.

### Metadatos

Los nombres incluyen:

- `sourcecosmetics:prefix`
- `sourcecosmetics:tag`
- `sourcecosmetics:namecolor`
- `sourcecosmetics:chatcolor`
- `sourcecosmetics:joinmsg`
- `sourcecosmetics:quitmsg`
- `sourcecosmetics:jointitle`

Un plugin consumidor puede leerlos sin depender de clases internas de SourceCosmetics.

## Creación y administración

Comando administrativo raíz: `/sourcecosmetics`, aliases `/scosmetics` y `/scos`.

| Subcomando | Función |
|---|---|
| `reload` | Recargar |
| `info` | Estado |
| `check` | Autocomprobación de configuración/catálogo |
| `list <tipo>` | Listar cosméticos |
| `add <tipo> <id> <precio> <formato>` | Crear cosmético |
| `price <tipo> <id> <precio>` | Cambiar precio |
| `toggle <tipo> <id>` | Activar/desactivar |
| `remove <tipo> <id>` | Eliminar |
| `give` / `take` | Dar o retirar |
| `test <jugador> <tipo> <id>` | Probar sin compra permanente |
| `reset <jugador>` | Restablecer equipamiento/compras |
| `quick <tipo> [lista]` | Generación rápida |
| `quick scan` | Buscar archivos rápidos |
| `import` | Importar compras/catálogo antiguo SourceChat 3.x |
| `coins give|take|set|balance` | Moneda interna |

La herramienta `/scosmetics check` revisa catálogos, formatos, moneda, integraciones, configuración y diseño de menús.

## Menús y archivos

- `config.yml`: idioma, moneda, efectos, integración y límites.
- `menus.yml`: diseño de tienda, categorías y confirmación.
- `lang/es.yml`, `lang/en.yml`: textos.
- `cosmetics/*.yml`: catálogo por tipo.
- `quick/`: entrada rápida por líneas de texto.
- Datos de compras/equipamiento persistidos por el plugin.

El idioma del servidor se configura con `language: es|en`. La documentación actual describe un idioma por servidor.

## Integración desde SourceChat 3.x

La migración permite importar catálogo, compras y cosméticos equipados desde la tienda antigua de SourceChat 3.x, sin borrar los datos anteriores. El comando documentado es `/scosmetics import`. Configura explícitamente la moneda si necesitas seguir usando el sistema antiguo de puntos.

## Límites conocidos

- Un plugin de tab externo puede sobrescribir el nombre visible o las entradas del tab.
- Las estelas se aplican a proyectiles `AbstractArrow`.
- El glow integrado es el contorno vanilla blanco; no simula glow de colores/animaciones de plugins externos.
- La integración con otro plugin de chat depende de sus placeholders o configuración.
- El sistema no debe asumir rangos genéricos como Rookie/Pro/Dragon: usa los rangos reales del servidor.
- No se debe habilitar dos veces el mismo sistema de formato de chat/tab.

Fuentes: [README](https://github.com/Mine-Source/Source-Cosmetics/blob/main/README.md) · [Releases](https://github.com/Mine-Source/Source-Cosmetics/releases)
