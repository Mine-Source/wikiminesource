# SourceEconomy

**Suite económica avanzada con mercados, comercio, banca, bolsa, empresas, impuestos y analítica.**

SourceEconomy gestiona la economía del servidor desde el juego mediante `/eco` y menús. Utiliza un ledger transaccional en SQLite y admite varias monedas y tipos de cuenta.

<badge color="success">Release estable consultada: v1.0.0</badge>

- Repositorio: [Mine-Source/Source-Economy](https://github.com/Mine-Source/Source-Economy)
- Descarga: [Source-Economy v1.0.0](https://github.com/Mine-Source/Source-Economy/releases/tag/v1.0.0)
- Documentación: [Instalación](https://github.com/Mine-Source/Source-Economy/blob/main/docs/INSTALLATION.md) · [Configuración](https://github.com/Mine-Source/Source-Economy/blob/main/docs/CONFIGURATION.md) · [Permisos](https://github.com/Mine-Source/Source-Economy/blob/main/docs/PERMISSIONS.md) · [API](https://github.com/Mine-Source/Source-Economy/blob/main/docs/API.md)

## Requisitos

| Elemento | Versión / estado |
|---|---|
| Java | 21 |
| Minecraft | 1.21.11 |
| Servidores | Paper, Spigot y Purpur |
| Vault | Opcional |
| PlaceholderAPI | Opcional |
| LuckPerms | Opcional |
| Almacenamiento | SQLite local |
| Folia | No soportado |
| Multi-servidor con la misma DB | No soportado |

La documentación de compatibilidad registra pruebas x86_64 en Paper, Purpur y Spigot 1.21.11. La matriz ARM64 de las seis combinaciones todavía aparece como pendiente en el documento de compatibilidad; no la des por aprobada.

## Modelo económico

### Monedas y cuentas

Puedes crear múltiples monedas, cada una con:

- Identificador.
- Nombre visible.
- Símbolo.
- Cantidad de decimales.
- Saldo inicial.
- Si puede transferirse entre jugadores.

El dinero se guarda en cuentas de jugador, banco, empresa, tesorería, sistema o escrow. Solo la cuenta de sistema puede quedar en negativo; las demás no deben caer por debajo de cero.

### Integridad monetaria

- Los importes usan `BigDecimal`, no `double`.
- Las operaciones económicas se ejecutan como transacciones atómicas.
- SQLite utiliza WAL y `synchronous: FULL` por defecto.
- Existen migraciones versionadas, respaldos automáticos y auditoría.
- Las comisiones e impuestos se enrutan a tesorería según configuración.

### Buzón y recuperación de objetos

Las operaciones de objetos vinculadas a operaciones económicas utilizan diarios durables, tokens de operación y recibos idempotentes. Tras un cierre abrupto, el sistema reconcilia operaciones pendientes para no reembolsar dos veces una operación ya confirmada ni perder una reserva no comprometida.

El inventario y SQLite no forman una transacción física única; el plugin usa un protocolo de recuperación con registros durables para gestionar esa frontera.

## Los 16 módulos

La configuración los permite activar/desactivar desde `config.yml`. Los cambios de módulo requieren reinicio.

| Módulo | Funciones |
|---|---|
| **Economy** | Saldos multimoneda, pagos, ranking, historial, ajustes administrativos, tasas e impuestos progresivos |
| **Shop** | Tienda central, categorías, compra/venta, stock, descuentos, límites y venta masiva |
| **Markets** | Mercados personalizados ilimitados, moneda, horario, rotación, stock, permisos e impuestos propios |
| **Auction House** | Ventas BIN y subastas con pujas, favoritos, comisión, tarifa y anti-sniping |
| **Bazaar** | Libro de órdenes de compra/venta, prioridad precio-tiempo, órdenes límite/mercado y ejecución parcial |
| **Traders** | Comerciantes conectados a NPCs por ID, ventana nativa de aldeano o menú personalizado |
| **Player Trade** | Intercambio bilateral de objetos y dinero con doble aceptación y confirmación final |
| **Player Shops** | Tiendas de jugadores con stock, precios, límites y comisiones |
| **Bank** | Cuentas personales y compartidas, miembros, depósitos, retiros, transferencias e intereses |
| **Stocks** | Bolsa, órdenes de mercado/límite, IPO, portfolios, cotizaciones e historial |
| **Companies** | Empresas predeterminadas y de jugadores, CEO, directivos, empleados, nómina, productos y contabilidad |
| **Treasury** | Tesorería, presupuesto, subsidios, recompensas, impuesto patrimonial y propuestas con votación |
| **Analytics** | Masa monetaria, circulación, inflación, rankings, instantáneas y alertas |
| **Sinks** | Sumideros monetarios: costes de yunque, mantenimiento y decaimiento por inactividad |
| **Personal Vault** | Almacén personal de varias páginas, precios/permisos y lista de objetos prohibidos |
| **Showcase** | Exhibidores físicos de objetos/texto vinculados a productos de tiendas y subastas |

### Economy

Comandos principales:

- `/balance [jugador]`: ver saldo.
- `/pay <jugador> <cantidad> [moneda]`: transferir.
- `/baltop [moneda]`: ranking.
- `/eco give|take|set`: ajustes administrativos desde el centro económico.

Las transferencias pueden tener comisión mínima y porcentaje configurable. El historial muestra operaciones de jugador y globales, y registra acciones administrativas.

### Shop y Markets

La tienda global administra categorías, precios, stock, descuentos y límites. `/sellall` vende todos los objetos vendibles del inventario.

Los mercados personalizados (`/markets`) permiten crear varios mercados con monedas propias, horarios y zonas horarias, permisos, rotación de productos, stock y tasas diferentes.

### Auction House y Bazaar

`/ah` tiene listados de compra inmediata (BIN) y subastas con pujas. Incluye favoritos, búsqueda/filtros, comisión y tarifa de publicación. El anti-sniping prolonga una subasta cuando entra una puja en los segundos finales, hasta un límite de extensiones.

`/bazaar` ofrece un libro de órdenes con prioridad precio-tiempo, órdenes límite y de mercado, ejecución parcial y reserva de dinero en escrow. Cancelar una orden devuelve el saldo reservado según las reglas de la operación.

### Traders e intercambio de jugadores

Los comerciantes pueden usar la ventana de aldeano para intercambios objeto-objeto o un menú propio para intercambios que incluyan dinero y comandos de recompensa. Se pueden enlazar a NPCs de otros plugins mediante ID; Citizens no es dependencia obligatoria.

`/trade <jugador>` crea una GUI bilateral. Ambos jugadores ofrecen objetos/dinero, aceptan, bloquean ofertas y realizan confirmación final. Cualquier cambio de oferta reinicia las aceptaciones. Incluye timeout, distancia opcional, cancelación y recuperación de objetos.

### Player Shops y Bank

`/pshop` permite tiendas propiedad de jugadores con costes/límites, precio, stock y comisión del servidor.

`/bank` gestiona cuentas personales y compartidas. Las cuentas compartidas tienen miembros; pueden recibir depósitos, retiros, transferencias e intereses periódicos con tasas diferentes.

### Stocks y Companies

`/stocks` permite comprar/vender acciones de empresas mediante órdenes. Incluye IPO, cambios de precio basados en desequilibrio de oferta/demanda, portfolios, coste medio, índice por capitalización, volumen, historial y dividendos.

`/company` permite crear empresas con ticker, jerarquía de miembros, permisos internos, salarios y nómina periódica, catálogo de productos/servicios, producción automática configurable, contabilidad, acciones y dividendos.

### Treasury y Analytics

`/treasury` concentra comisiones e impuestos y permite presupuestos, subsidios periódicos, recompensas por acciones de juego, impuesto al patrimonio y proyectos propuestos/votados por jugadores.

`/ecostats` presenta masa monetaria, circulación, inflación, velocidad del dinero, rankings y alertas de concentración de riqueza, grandes transferencias, crecimiento monetario y tesorería baja.

### Sinks, Personal Vault y Showcase

Los sumideros monetarios eliminan dinero o lo envían a tesorería según el destino configurado. La documentación incluye costes de yunque, mantenimiento de tienda/empresa y decaimiento por inactividad.

El vault personal ofrece páginas adicionales sujetas a permisos o precios y una blacklist configurable.

Los showcases permiten exponer físicamente objetos/texto en el mundo para productos de tiendas o subastas.

## Comandos principales

| Comando | Función |
|---|---|
| `/eco` | Administración, editores y módulos |
| `/balance`, `/pay`, `/baltop` | Economía general |
| `/shop`, `/sellall` | Tienda y venta masiva |
| `/markets` | Mercados personalizados |
| `/ah` | Casa de subastas |
| `/bazaar` | Libro de órdenes |
| `/trader open` | Abrir comerciante |
| `/trade` | Intercambio de jugadores |
| `/pshop` | Tiendas de jugadores |
| `/bank` | Banco |
| `/stocks` | Bolsa |
| `/company` | Empresas |
| `/treasury` | Tesorería e impuestos |
| `/ecostats` | Analítica |
| `/mailbox` | Entregas pendientes |
| `/vault` | Almacén personal |
| `/showcase` | Exhibidores |

`/eco backup` crea un respaldo manual. `/eco restore <archivo>` se realiza **solo desde consola y con todos los jugadores desconectados**.

## Permisos

Nodos importantes incluyen:

- `economycore.use`, `economycore.pay`, `economycore.trade`.
- `economycore.admin` y nodos de administración por módulo.
- `economycore.tax.exempt` para exención de impuestos.
- `economycore.ah.sell`, `economycore.company.create`, `economycore.pshop.create`, `economycore.bank.create`.
- `economycore.ah.limit.N`, `economycore.pshop.limit.N`.
- `economycore.vault.use` y nodos de páginas adicionales.
- `economycore.sinks.bypass`.

Revisa la [tabla completa de permisos](https://github.com/Mine-Source/Source-Economy/blob/main/docs/PERMISSIONS.md). Los nodos de administración de módulos suelen ser OP por defecto.

## Integraciones y API

- Vault: proveedor de economía opcional; prioridad NORMAL por defecto.
- PlaceholderAPI: expansión `economycore`.
- LuckPerms: dependencia opcional; los permisos se asignan mediante el sistema Bukkit.
- NPCs: conexión mediante ID de comerciante, sin Citizens obligatorio.

SourceEconomy ofrece `com.economycore.api.EconomyAPI` por Bukkit ServicesManager. Las lecturas/escrituras devuelven `CompletableFuture`; no bloquees el hilo principal con `get()` o `join()`. Utiliza `BigDecimal` y no `double`. La transferencia directa por API no aplica necesariamente las tarifas de Vault.

## Configuración, respaldos y actualización

Datos bajo `plugins/Source-Economy/`, incluyendo:

- `config.yml` y `messages.yml`.
- `data/economy.db`.
- `data/backups/`.
- `data/mailbox-recovery/`.

Se generan respaldos al inicio, periódicamente, al apagar normalmente y antes de migraciones. No edites archivos SQLite, WAL o diarios mientras el servidor esté funcionando.

No uses Bukkit `/reload` ni PlugMan. Detén el servidor antes de reemplazar el JAR. Las migraciones son hacia adelante; para volver atrás, restaura la carpeta completa anterior junto con el JAR correspondiente.

## Matriz de pruebas y límites

La documentación CI describe compilación Paper y Spigot, comprobaciones de reproducibilidad, arranque Paper/Purpur/Spigot 1.21.11, probes de Vault/PlaceholderAPI/LuckPerms, 1.000 transferencias concurrentes, terminación forzada del proceso en operaciones de objetos y backup/restore.

Límites expresos:

- No Folia.
- No MySQL, MariaDB, PostgreSQL, Redis ni base de datos compartida entre servidores.
- SQLite solo para una instancia de servidor.
- No afirmes soporte ARM64 para toda la matriz mientras los jobs correspondientes sigan pendientes.
- Las pruebas automatizadas no significan que todos los menús hayan sido recorridos manualmente.

Fuentes adicionales:

- [README completo](https://github.com/Mine-Source/Source-Economy/blob/main/README.md)
- [Compatibilidad del ecosistema](https://github.com/Mine-Source/Source-Economy/blob/main/docs/ECOSYSTEM-COMPATIBILITY.md)
- [Validación de preproducción](https://github.com/Mine-Source/Source-Economy/blob/main/docs/PRE-PRODUCTION.md)
- [Changelog](https://github.com/Mine-Source/Source-Economy/blob/main/CHANGELOG.md)
