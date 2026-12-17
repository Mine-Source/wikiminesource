# Arquitectura y responsabilidades del ecosistema

Los plugins Mine-Source están pensados como productos independientes, no como un único plugin gigante. Puedes instalar solo los que necesites. Cada uno conserva su propia configuración, permisos, almacenamiento y ciclo de actualización.

## Qué plugin debe encargarse de cada cosa

| Necesidad | Plugin responsable | No confundir con |
|---|---|---|
| Comandos y utilidades generales, AFK, preferencias y estaciones virtuales | SourceCore | Administración del staff |
| Perfiles administrativos, inventarios online, notas, reportes, HelpOP, mantenimiento y auditoría | SourceAdmin | Essentials, permisos o sanciones propias |
| Saldos, pagos, tiendas, mercados, transacciones, banco e impuestos | SourceEconomy | Monedas cosméticas o placeholders |
| Formato de chat, canales, filtros, mensajes privados y correo | SourceChat | Chat staff de SourceAdmin |
| Homes, warps, portales, TPA, RTP y spawn | SourceWarp | Teletransporte administrativo genérico |
| Partidas, arenas, eventos y resultados de minijuegos | SourceGames | Herramientas administrativas |
| Apariencia, tags, prefijos, partículas y efectos | SourceCosmetics | Sistema de chat |
| Detección de trampas y señales de red/protocolo | SourceAnticheatVolt | Limitadores operativos de SourceCore |

## Independencia

- Ningún plugin Source debe necesitar otro plugin Source para arrancar.
- Las integraciones se detectan de forma opcional y se aíslan detrás de adaptadores o servicios.
- La ausencia de una integración no debe romper funciones no relacionadas.
- Los proveedores externos mantienen la autoridad de sus propios datos. Un adaptador no debe escribir directamente en bases de datos privadas de otro plugin.
- No se requiere BungeeCord, Redis, MySQL ni un panel web central para utilizar el conjunto básico de plugins.

## Ejemplo de servidor por capas

Una instalación típica puede combinar:

1. **Base operativa:** SourceCore para las utilidades generales y el diagnóstico.
2. **Administración:** SourceAdmin para el trabajo del equipo y la atención de solicitudes.
3. **Comunicación:** SourceChat para el chat de jugadores y SourceCosmetics para personalizar su presentación.
4. **Economía:** SourceEconomy para saldos, comercio y sistemas económicos; Vault sirve como puente para consumidores compatibles.
5. **Movilidad:** SourceWarp para el mapa, las casas, portales y teletransportes.
6. **Contenido:** SourceGames para partidas y eventos.
7. **Protección:** SourceAnticheatVolt para análisis anticheat en la plataforma que su documentación soporte.

Es una distribución de responsabilidades, no una lista de dependencias obligatorias. Configura cada módulo y permiso según las reglas de tu servidor.

## Posibles solapamientos de comandos

Algunos plugins pueden compartir nombres de comandos con otros productos, por ejemplo `/home`, `/warp`, `/spawn`, `/back`, `/tpa`, `/help` o `/list`. Antes de activar un plugin nuevo:

- Revisa si otro plugin ya registra el mismo comando.
- Decide cuál de ellos será el responsable de esa función.
- Desactiva el módulo equivalente del otro plugin cuando corresponda.
- Comprueba los comandos namespaced y los avisos de la consola.
- Prueba con un jugador normal y con cada rango de staff.

SourceWarp documenta expresamente un modo de resolución de conflictos de comandos; SourceCore también dispone de una opción para no apropiarse de comandos integrados del servidor.

## Compatibilidad y certificación

La política de MineSource Universe exige Paper y Spigot como objetivos simultáneos para los ocho plugins Bukkit; Purpur puede añadirse como matriz adicional. Velocity está permitido únicamente como complemento proxy de SourceAnticheatVolt.

Esa política de destino **no significa que cada proyecto ya tenga la misma evidencia de runtime**. Consulta la ficha individual y la [matriz de compatibilidad de Universe](https://github.com/Mine-Source/MineSource-Universe/blob/main/docs/platform-compatibility.md). A fecha de corte del informe del 16 de diciembre de 2026, la auditoría global todavía indicaba cobertura y aceptación pendientes en todos los proyectos.
