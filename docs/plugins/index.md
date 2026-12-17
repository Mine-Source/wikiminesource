# Catálogo completo de plugins

Este catálogo cubre los ocho repositorios registrados en `Mine-Source/MineSource-Universe/catalog/plugins.json`. La información se comprobó contra los README, documentación, descriptores, changelogs, manifests y Releases de los repositorios el **17 de diciembre de 2026**.

> **Importante:** “última versión publicada” no siempre significa “última versión de código”. Cuando el proyecto solo tiene una candidata o artefactos de Actions, esta página lo indica expresamente.

## Estado de publicación

| Plugin | Versión o referencia comprobada | Estado visible en el repositorio |
|---|---|---|
| SourceCore | [v1.0.11](https://github.com/Mine-Source/Source-Core/releases/tag/v1.0.11) · 16 dic 2026 | Release estable. El README principal todavía menciona 1.0.10; la Release v1.0.11 es posterior. |
| SourceAdmin | `1.1.0-rc.1` en main | Candidata de preproducción. Las Releases visibles son builds anteriores; no tratar RC como estable. |
| SourceEconomy | [v1.0.0](https://github.com/Mine-Source/Source-Economy/releases/tag/v1.0.0) · 15 dic 2026 | Release estable 1.0.0. |
| SourceChat | [4.1.1 / build-1275](https://github.com/Mine-Source/Source-Chat/releases/tag/build-1275) · 9 dic 2026 | Release de build con JAR 4.1.1. |
| SourceWarp | [v1.0.84](https://github.com/Mine-Source/Source-Warp/releases/tag/v1.0.84) · 16 dic 2026 | Release publicada con JAR 1.0.84. |
| SourceGames | 1.4.4 en documentación de candidata | La Release visible más reciente es v1.4.2 marcada como pre-release. La 1.4.4 se distribuye como artefacto de preproducción de Actions. |
| SourceCosmetics | [build-203](https://github.com/Mine-Source/Source-Cosmetics/releases/tag/build-203) · 9 dic 2026 | Release de build con JAR 1.0.0. |
| SourceAnticheatVolt | Rama principal y artefactos de Actions | No se encontró una GitHub Release publicada en el endpoint consultado. No hay versión estable etiquetada que esta wiki pueda recomendar como release. |

## Fichas completas

### Infraestructura y administración

- [SourceCore](source-core.md) — herramientas de jugador, limitadores, protección y rendimiento.
- [SourceAdmin](source-admin.md) — staff, casos, reportes, mantenimiento y auditoría.

### Sistemas del servidor

- [SourceEconomy](source-economy.md) — economía, mercados, comercio, banca, empresas y tesorería.
- [SourceChat](source-chat.md) — chat, canales, filtros, correo y Discord.
- [SourceWarp](source-warp.md) — teletransporte, homes, warps, portales y RTP.
- [SourceGames](source-games.md) — eventos y ocho modalidades de minijuego.
- [SourceCosmetics](source-cosmetics.md) — tienda, colección y efectos cosméticos.

### Protección

- [SourceAnticheatVolt](source-anticheatvolt.md) — anticheat para Paper y módulo proxy de Velocity.

## Descargas oficiales

Utiliza siempre la página **Releases** de cada repositorio:

| Plugin | Releases |
|---|---|
| SourceCore | [GitHub Releases](https://github.com/Mine-Source/Source-Core/releases) |
| SourceAdmin | [GitHub Releases](https://github.com/Mine-Source/Source-Admin/releases) |
| SourceEconomy | [GitHub Releases](https://github.com/Mine-Source/Source-Economy/releases) |
| SourceChat | [GitHub Releases](https://github.com/Mine-Source/Source-Chat/releases) |
| SourceWarp | [GitHub Releases](https://github.com/Mine-Source/Source-Warp/releases) |
| SourceGames | [GitHub Releases](https://github.com/Mine-Source/Source-Games/releases) |
| SourceCosmetics | [GitHub Releases](https://github.com/Mine-Source/Source-Cosmetics/releases) |
| SourceAnticheatVolt | [GitHub Actions](https://github.com/Mine-Source/Source-AnticheatVolt/actions) |

No descargues JARs de repositorios de prueba privados. `Source-Litebans-Test-Private`, por ejemplo, es un repositorio de activos de compatibilidad y no un plugin distribuible.
