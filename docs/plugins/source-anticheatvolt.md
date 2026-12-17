# SourceAnticheatVolt

**Anticheat server-side para Paper, con componente proxy complementario para Velocity.**

SourceAnticheatVolt inspecciona señales de movimiento, combate, inventario, interacción y protocolos para identificar comportamientos sospechosos. Su arquitectura separa código común, integración Paper, módulo Velocity e integraciones opcionales.

**Publicación:** no se encontró una GitHub Release etiquetada en el repositorio al revisar el 17 de diciembre de 2026. Descarga solo artefactos de Actions asociados a commits que se estén validando; no hay una release estable publicada que esta wiki pueda recomendar.

- Repositorio: [Mine-Source/Source-AnticheatVolt](https://github.com/Mine-Source/Source-AnticheatVolt)
- Builds y pruebas: [GitHub Actions](https://github.com/Mine-Source/Source-AnticheatVolt/actions)
- README: [Documentación principal](https://github.com/Mine-Source/Source-AnticheatVolt/blob/main/README.md)
- Validación: [Matriz runtime y falsos positivos](https://github.com/Mine-Source/Source-AnticheatVolt/blob/main/docs/VALIDATION.md)
- Inteligencia IP: [Fuentes y privacidad](https://github.com/Mine-Source/Source-AnticheatVolt/blob/main/docs/IP_INTELLIGENCE.md)
- Licencias/avisos: [NOTICE.md](https://github.com/Mine-Source/Source-AnticheatVolt/blob/main/NOTICE.md)

## Requisitos y arquitectura

| Componente | Plataforma documentada |
|---|---|
| Servidor de Minecraft | Paper 1.21.11; versiones nuevas solo con adaptador de protocolo incluido y verificado |
| Java | 21 |
| Proxy complementario | Velocity |
| Build | Gradle Wrapper |
| Folia / plataformas antiguas | No declaradas como compatibles |

El componente servidor y el companion Velocity son artefactos distintos. Instala el JAR Paper en los backends que deban realizar detecciones y el JAR Velocity en el proxy cuando utilices esa topología.

El proyecto declara que el ecosistema MineSource Universe permite Velocity únicamente para el módulo proxy de SourceAnticheatVolt; esa excepción no sustituye las pruebas de servidor Paper/Spigot que exija la política común.

### Módulos del proyecto

- `common`: API compartida, checks, configuración, almacenamiento y mensajería de proxy.
- `spigot`: integración con Paper, comandos, eventos y adaptadores de plataforma.
- `velocity`: componente companion para proxy.
- Integraciones comunes opcionales: LiteBans, AdvancedBan y ViaVersion.
- Integraciones Paper opcionales: Essentials y WorldGuard v7.

## Áreas de detección

El repositorio contiene módulos de detección y controles para categorías como:

- **Movimiento:** fly, speed, step, spider, strafe, timer, jesus, elytrafly, airjump, nofall, noslowdown, sneak, motion, groundspoof.
- **Combate:** aim/forcefield, reach, autoclick, critical, fastbow y superknockback.
- **Interacciones y colocación:** airplace, scaffold, fastplace, faststairs, nuker, xray y world-downloader.
- **Inventario y uso:** inventorymove, autosteal, fasteat y antipotion.
- **Paquetes y red:** incorrectpacket, unexpectedpacket y pingspoof.
- **Casos especiales:** nombres inválidos/prohibidos, máximo de jugadores por IP, McLeaks, toolbox, VPN y crashers.

La existencia de un archivo de módulo no significa que esté habilitado por defecto ni que su umbral esté calibrado para todas las modalidades de juego. Consulta los YAML efectivos en la versión instalada.

## Comandos y permisos

Comando principal: `/volt`.

Comandos documentados para el servidor:

- `/volt-report`
- `/volt-ban` y `/volt-unban`
- `/volt-kick`
- `/volt-mod`
- `/volt-lang`
- `/volt-clearchat` y `/volt-lockchat`
- `/volt-warn`

En Velocity también se documenta `/volt`.

Permisos destacados:

- `volt.*`
- `volt.admin`
- `volt.alert`
- `volt.check`
- `volt.managecheat`
- `volt.report`, `volt.ban`, `volt.unban`, `volt.kick`, `volt.warn`
- `volt.bypass.all` y `volt.bypass.<check>`

Los permisos específicos y su comportamiento se deben revisar en la configuración/descriptor de la versión que se esté probando.

## Comunicación segura Paper ↔ Velocity

Cuando los backends Paper y el proxy Velocity intercambian mensajes por el canal interno `sourcevolt:anticheatvolt`, configura el mismo secreto compartido en todas las instancias participantes.

La documentación indica que el protocolo utiliza:

- HMAC-SHA256.
- Ventana de frescura temporal.
- Nonce aleatorio.
- Comparación de MAC en tiempo constante.
- Límites de payload.
- Rechazo de replay.

Si el secreto falta, es corto o no coincide, los mensajes entre plataformas se rechazan (fail closed). Genera un secreto fuerte, no lo subas a GitHub ni lo publiques en logs, y reinicia todos los nodos después de cambiarlo.

## Predicción, historial y evidencias

El plugin tiene mecanismos de observación y reconstrucción temporal para apoyar algunas comprobaciones:

- Colisiones basadas en las formas nativas de Paper, entidades colisionables y borde del mundo.
- Subpasos de movimiento acotados y sin forzar carga síncrona de chunks en la predicción.
- Registro limitado de cambios por jugador y visor, con historial de bloques y snapshots de entidades.
- Rewind por timestamps del servidor y estimación conservadora de latencia, no por el reloj del cliente.
- Consultas históricas incompletas o ambiguas se tratan como desconocidas en lugar de inferir una violación.
- El sistema de evidencias guarda extractos y estadísticas acotadas para revisar candidatos.

Estas capacidades son complejas y tienen límites expresos: no son una réplica íntegra y exacta de todo el mundo cliente-servidor ni un motor de física vanilla completo.

### Shadow prediction

La predicción en sombra recopila muestras/residuos para calibración. Está desactivada por defecto y no sanciona ni genera alertas. Sirve para observar trazas compatibles con el modelo parcial, no para certificar la precisión de detección.

## Sanciones escalonadas: configuración segura

Las acciones automáticas de kick, ban y setback requieren habilitar explícitamente:

`punishments.staged.enabled: true`

El valor predeterminado es **false**. Mantén las sanciones automáticas desactivadas mientras reúnes trazas de juego legítimo, estudias falsos positivos y calibras cada check. Un build verde o una prueba sintética no bastan para autorizar castigos automáticos.

Scaffold Rise está documentado como señal de evidencia/advertencia pendiente de calibración real. No debe convertirse en sanción automática sin datos de juego legítimo y aprobación explícita.

## Inteligencia de IP y privacidad

El módulo de inteligencia IP puede descargar feeds públicos para hacer consultas localmente sobre:

- Rangos VPN IPv4/IPv6.
- Redes no residenciales/datacenter (señal amplia de hosting).
- Direcciones de salida Tor.

La comprobación de login no envía la IP del jugador a una API de reputación. La actualización de listas es asíncrona y mantiene snapshots locales versionados. La coincidencia con hosting no debe ser suficiente por sí sola para expulsar o banear. El VPN Checker está desactivado por defecto.

La fuente Tor no representa una base genérica de cualquier proxy HTTP/SOCKS. Una coincidencia de reputación es una señal, no prueba de trampa.

## Configuración y datos

Carpeta de datos:

- `plugins/SourceAnticheatVolt/config.yml`
- `bans.yml`
- `warns.yml`
- `modules/`
- `lang/`
- `vpn-intelligence/`
- `movement-traces/` cuando se exportan trazas.

Realiza copia de seguridad de toda la carpeta antes de actualizar. Configura el secreto proxy en cada nodo antes de esperar que funcionen las alertas y reportes entre servidores.

## Integraciones

- LiteBans y AdvancedBan: módulos opcionales para proveedores de sanciones.
- ViaVersion: integración opcional de protocolo.
- Essentials: integración Paper opcional.
- WorldGuard v7: integración Paper opcional.

La presencia del proveedor no significa que la integración esté automáticamente disponible en todas sus versiones. Revisa API, versión, configuración y pruebas reales.

## Construcción y validación

Con JDK 21 utiliza el Gradle Wrapper:

```bash
./gradlew clean build
./gradlew :common:test :spigot:test
```

Windows:

```powershell
.\gradlew.bat clean build
```

El workflow documentado compila los módulos y empaqueta los artefactos Paper y Velocity. El smoke runtime inicia Paper 1.21.11 y Velocity 3.4.0-SNAPSHOT y comprueba que el plugin habilite. Esto valida carga/inicio, no precisión de detección, comportamiento con jugadores reales ni seguridad contra falsos positivos.

## Validación obligatoria antes de usar sanciones

La guía oficial exige pruebas reales en Paper y Velocity con casos de:

- Colisiones: slabs, escaleras, vallas, puertas, trampillas, líquidos, honey/slime y techos bajos.
- Límites de chunks cargados/descargados.
- World replication y límites de historial.
- Latencia 0–500 ms, jitter y pérdida de paquetes.
- Movimiento normal, sprint, sneak, elytra, agua, escalada y vehículos.
- Scaffold y construcción legítima.
- Carga y memoria en redes de 1–100 jugadores.
- Revisión de logs y muestras etiquetadas como legítimas, abuso confirmado o inconclusas.

La guía CI deja claro que un smoke workflow no demuestra gameplay correctness ni seguridad de falsos positivos. La auditoría Universe también identifica trabajo pendiente de corpus real y validación de comportamiento.

Fuentes:

- [README](https://github.com/Mine-Source/Source-AnticheatVolt/blob/main/README.md)
- [Runtime validation](https://github.com/Mine-Source/Source-AnticheatVolt/blob/main/docs/VALIDATION.md)
- [IP Intelligence](https://github.com/Mine-Source/Source-AnticheatVolt/blob/main/docs/IP_INTELLIGENCE.md)
