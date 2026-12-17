# Ecosistema Mine-Source

Mine-Source desarrolla un conjunto de plugins para ampliar servidores Minecraft. Cada proyecto tiene una responsabilidad concreta y se puede instalar por separado. Las integraciones son opcionales salvo que la documentación de un módulo indique lo contrario.

## Los ocho proyectos del catálogo oficial

| Proyecto | Responsabilidad | Documentación |
|---|---|---|
| [SourceCore](../plugins/source-core.md) | Utilidades de jugador, administración general, protección operativa y rendimiento | [Source-Core](../plugins/source-core.md) |
| [SourceAdmin](../plugins/source-admin.md) | Herramientas del staff, investigación, reportes, mantenimiento y auditoría | [Source-Admin](../plugins/source-admin.md) |
| [SourceEconomy](../plugins/source-economy.md) | Economía, cuentas, comercio, mercados, empresas e impuestos | [Source-Economy](../plugins/source-economy.md) |
| [SourceChat](../plugins/source-chat.md) | Chat, canales, mensajería, filtros y moderación de comunicaciones | [Source-Chat](../plugins/source-chat.md) |
| [SourceWarp](../plugins/source-warp.md) | Warps, homes, TPA, RTP, spawn y portales | [Source-Warp](../plugins/source-warp.md) |
| [SourceGames](../plugins/source-games.md) | Minijuegos, arenas y eventos programados | [Source-Games](../plugins/source-games.md) |
| [SourceCosmetics](../plugins/source-cosmetics.md) | Tienda de cosméticos, colecciones y efectos visuales | [Source-Cosmetics](../plugins/source-cosmetics.md) |
| [SourceAnticheatVolt](../plugins/source-anticheatvolt.md) | Detección anticheat y componente complementario para Velocity | [Source-AnticheatVolt](../plugins/source-anticheatvolt.md) |

El [catálogo de plugins](../plugins/index.md) reúne las versiones publicadas, plataformas declaradas, descargas y estado de cada proyecto.

## Cómo se reparten las funciones

La idea es evitar que ocho plugins hagan lo mismo:

- **SourceCore** cubre utilidades generales y diagnóstico del servidor.
- **SourceAdmin** organiza el trabajo del staff. No es otro Essentials ni otro sistema de sanciones.
- **SourceChat** es dueño del chat público, los canales y sus filtros.
- **SourceEconomy** es dueño de los saldos y las transacciones.
- **SourceWarp** controla la navegación y los teletransportes.
- **SourceGames** controla las partidas, arenas y eventos.
- **SourceCosmetics** administra los cosméticos y publica sus datos para otros plugins.
- **SourceAnticheatVolt** observa comportamientos y protocolos para detectar posibles trampas.

Consulta [Arquitectura y límites](arquitectura.md) antes de instalar varios plugins que toquen comandos similares, y [Integraciones](integraciones.md) para conectar servicios externos sin crear dependencias innecesarias.

## Estado y garantías

El código, las versiones y las pruebas cambian con cada actualización. Una compilación exitosa no demuestra por sí sola que un plugin esté libre de errores ni que todos sus módulos hayan pasado pruebas de aceptación.

MineSource Universe mantiene una auditoría común y establece que la certificación exige evidencia del mismo commit y artefacto, inventario completo de funciones, pruebas de integración y validación en las plataformas exigidas. La auditoría con fecha de corte **16 de diciembre de 2026** indica que ninguno de los ocho plugins tenía todavía la certificación completa *Production Assurance Passed* bajo ese estándar.

- [MineSource Universe](https://github.com/Mine-Source/MineSource-Universe)
- [Auditoría de preparación para producción](https://github.com/Mine-Source/MineSource-Universe/blob/main/docs/audits/2026-12-16-ecosystem-production-readiness.md)
- [Política de compatibilidad Paper y Spigot](https://github.com/Mine-Source/MineSource-Universe/blob/main/docs/platform-compatibility.md)
- [Criterios de certificación](https://github.com/Mine-Source/MineSource-Universe/blob/main/docs/release-gates.md)

> **Alcance del catálogo:** el catálogo oficial consultado contiene ocho plugins. SourceFishing aparece mencionado en un documento de arquitectura histórico, pero no aparece como repositorio de plugin dentro del catálogo actual disponible; por eso no se publica una ficha funcional ni se le atribuyen características.
