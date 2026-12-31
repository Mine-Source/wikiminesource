# Aceleración de ingeniería y cierre de proyectos Mine-Source

**Estado:** método de trabajo aprobado para investigar y acelerar el cierre de Source-Chat y Source-Minions.  
**Objetivo:** reducir drásticamente el tiempo de finalización sin sacrificar integridad, rendimiento, seguridad ni preparación para producción.  
**Principio:** la afirmación de que el trabajo puede hacerse «10 veces más rápido» se trata como una hipótesis medible, no como un hecho demostrado.

## 1. Por qué se documenta

En las sesiones de trabajo de Source-Chat y Source-Minions se señaló que el avance había tomado demasiado tiempo y que un ingeniero externo considera posible terminar el trabajo mucho más rápido. La respuesta correcta no es defender el ritmo anterior ni prometer una cifra arbitraria: es revisar el proceso completo, localizar el cuello de botella y medir un método alternativo sobre tareas comparables.

Esta guía convierte esa observación en un procedimiento reutilizable para los proyectos Mine-Source.

## 2. Qué significa realmente «10 veces más rápido»

La comparación debe separar:

1. **Tiempo de ciclo:** desde que una tarea está lista para comenzar hasta que queda integrada y aceptada.
2. **Tiempo activo:** tiempo real dedicado a investigar, modificar y revisar código.
3. **Tiempo bloqueado:** esperas por contexto, herramientas, CI, permisos, decisiones o información.
4. **Retrabajo:** tiempo invertido en corregir cambios incompletos, regresiones o documentación incorrecta.
5. **Calidad del resultado:** criterios de aceptación cumplidos, defectos introducidos, regresiones y validaciones pendientes.

Una mejora de 10× solo puede afirmarse para una categoría de trabajo comparable cuando el tiempo medido cae a una décima parte y se mantienen los criterios de aceptación y calidad. No se debe comparar una tarea pequeña con una refactorización compleja, ni equiparar «líneas generadas» con trabajo terminado.

**Fórmula:** aceleración = tiempo de referencia / tiempo nuevo.  
Ejemplo: una tarea equivalente que antes requería 100 minutos y ahora requiere 10 minutos representa 10×, siempre que ambas pasen la misma aceptación.

## 3. Investigación técnica obligatoria antes de seguir programando

Cada proyecto debe comenzar con una auditoría de estado basada en el repositorio, no en recuerdos ni en mensajes aislados.

### 3.1 Reconstruir el estado real

- Identificar repositorio, rama activa, HEAD y rama base.
- Identificar commits recientes, PR abiertos, PR cerrados y checkpoints.
- Comparar rama de trabajo con `main`; determinar qué está integrado y qué no.
- Leer el plan de fases, auditorías, changelog, README y documentación de operación.
- Inventariar módulos implementados, parcialmente implementados, duplicados, obsoletos y pendientes.
- Localizar TODO/FIXME, stubs, implementaciones provisionales y rutas sin uso.
- Revisar workflows, comandos de build, cachés y resultados de CI existentes.
- Separar fallos demostrados, riesgos plausibles y asuntos que solo pueden verificarse en un servidor real.

No se deben recrear ramas, PR o checkpoints que ya existan. No se debe reescribir `main` ni eliminar ramas durante la fase de trabajo.

### 3.2 Crear un mapa de finalización

Cada pendiente se registra con:

| Campo | Descripción |
|---|---|
| ID | Identificador estable |
| Área | Módulo o subsistema |
| Estado | Pendiente, en curso, implementado, revisado o validado |
| Evidencia | Archivo, clase, método, commit, PR o salida de CI |
| Dependencias | Trabajo que debe terminar antes |
| Riesgo | Bajo, medio o alto |
| Esfuerzo | Estimación en bloques pequeños |
| Aceptación | Condición verificable para darlo por terminado |
| Validación | Automática, revisión de código o servidor real |

El inventario debe distinguir **implementado** de **verificado**. Que una clase exista o compile no demuestra que el flujo funcione correctamente en producción.

## 4. Método para acelerar el trabajo

### 4.1 Trabajar por lotes pequeños y verticales

Dividir una tarea grande en cambios que puedan revisarse y aceptarse de forma independiente. Cada lote debe tener un objetivo único, alcance acotado, archivos afectados identificados y criterios de aceptación claros.

Evitar:
- Reescribir subsistemas completos cuando una corrección localizada resuelve el problema.
- Cambiar API, almacenamiento, GUI y configuración en un único lote sin necesidad.
- Abrir PR nuevos cuando ya hay uno o una rama de trabajo válida.
- Volver a auditar desde cero sin consultar el último checkpoint.
- Repetir manualmente búsquedas, compilaciones o verificaciones idénticas.

### 4.2 Reducir esperas y trabajo repetido

- Mantener un único registro de estado por proyecto.
- Reutilizar resultados de inspección mientras el commit no cambie.
- Ejecutar en paralelo únicamente inspecciones independientes y seguras.
- Agrupar lecturas de archivos y búsquedas por subsistema.
- Usar scripts para inventarios repetibles, detección de duplicados y comprobaciones mecánicas.
- Aplicar caché de dependencias/build cuando sea segura y esté soportada.
- Evitar ejecutar varias veces el mismo build sin cambios relevantes.
- Usar CI de forma selectiva durante la implementación y una validación final completa al cerrar el trabajo.
- Automatizar generación de documentación repetitiva sin sustituir la revisión humana.

La concurrencia no debe introducir escrituras simultáneas sobre el mismo archivo, rama o recurso. Las modificaciones dependientes deben ejecutarse en orden.

### 4.3 Usar IA y herramientas como aceleradores, no como evidencia

La IA puede ayudar a:
- Trazar llamadas y dependencias entre módulos.
- Resumir grandes áreas del repositorio.
- Detectar patrones repetidos y posibles duplicaciones.
- Proponer cambios mecánicos y refactorizaciones acotadas.
- Crear listas de aceptación y documentación.
- Revisar diffs en busca de omisiones.

Toda modificación generada debe contrastarse con el código real, el contrato existente y los criterios de aceptación. Una respuesta convincente, un diff grande o una compilación exitosa no prueban corrección funcional.

### 4.4 Atacar primero el cuello de botella

Antes de optimizar, registrar dónde se consume el tiempo: lectura/contexto, decisiones, edición, compilación, CI, revisión, esperas o retrabajo. Mejorar primero la causa que domina el tiempo total. No optimizar una fase que representa una fracción pequeña del ciclo.

## 5. Métricas de control

Registrar una línea base por proyecto y actualizarla al cerrar cada bloque.

| Métrica | Qué revela |
|---|---|
| Tiempo desde inicio hasta aceptación | Velocidad real de entrega |
| Tiempo activo frente a bloqueado | Dónde se pierde tiempo |
| Tamaño del lote | Si los cambios son revisables |
| Tasa de aceptación al primer intento | Calidad del trabajo inicial |
| Retrabajo por lote | Coste de errores y omisiones |
| Builds correctos / fallidos | Estabilidad de integración |
| Defectos y regresiones encontrados | Calidad del resultado |
| Pendientes reabiertos | Precisión de la auditoría |
| Validaciones de servidor pendientes | Distancia hasta producción |

No usar líneas de código, número de commits, cantidad de PR ni volumen de texto generado como medida aislada de productividad.

## 6. Plan de ejecución por proyecto

### Source-Chat

Repositorio: [Mine-Source/Source-Chat](https://github.com/Mine-Source/Source-Chat)

1. Recuperar la planificación maestra de 12 fases y su distribución en tres bloques.
2. Reconciliar cada fase con el estado actual de la rama/checkpoint y los PR existentes.
3. Verificar qué partes del Bloque 1 están realmente completas; no asumir que un resumen equivale a una aceptación técnica.
4. Agrupar pendientes por subsistema y dependencias, evitando mezclar correcciones de conflictos entre plugins con fases funcionales.
5. Priorizar cambios de alto impacto y bajo riesgo; luego abordar las partes arquitectónicas más complejas.
6. Mantener el alcance de Source-Chat separado de Source-Economy y otros plugins. El correo/buzón debe tener un propietario funcional inequívoco dentro del ecosistema y no duplicarse entre plugins.
7. Para recompensas de chatgames, conservar comandos configurables definidos por el administrador en vez de asumir una implementación económica rígida.
8. Dejar las pruebas de servidor para el cierre del trabajo de código, sin confundir esa preferencia con permiso para declarar producción lista sin validación.

La planificación histórica conocida organiza las 12 fases así: **Bloque 1: fases 0–3; Bloque 2: fases 4–7; Bloque 3: fases 8–11**. El estado exacto de cada fase debe reconstruirse desde el repositorio y el checkpoint vigente antes de continuar.

### Source-Minions

Repositorio: [Mine-Source/Source-Minions](https://github.com/Mine-Source/Source-Minions)

1. Recuperar la rama de trabajo y el checkpoint más reciente; no reiniciar el proyecto ni duplicar trabajo.
2. Reconciliar la hoja de ruta, changelog, commits y PR con el código existente.
3. Separar mejoras rápidas de alto valor de sistemas grandes para versiones posteriores.
4. Mantener el objetivo de minions visualmente más pequeños, próximos a la escala de Hypixel, como requisito de presentación explícito.
5. Revisar primero flujos críticos de persistencia, entrega de drops, reinicios y recuperación que estén pendientes de validación.
6. No declarar terminada la fiabilidad de almacenamiento solo porque el código compile.
7. Mantener las pruebas de servidor para el final, después de completar la implementación y revisión de código.

El último checkpoint histórico disponible en esta documentación contextual corresponde a `work/update-system-v1`, commit `e854371b6402a082bbbdfcfbca401d818beea172`. Este dato es una pista de recuperación, no una confirmación de que siga siendo el HEAD actual: debe verificarse contra GitHub antes de usarlo.

## 7. Orden de cierre recomendado

1. **Reconciliación:** recuperar el estado actual y eliminar incertidumbre sobre qué falta.
2. **Cierre rápido:** terminar pendientes pequeños, independientes y de bajo riesgo.
3. **Cierre funcional:** completar flujos de usuario y administración con criterios verificables.
4. **Integridad:** revisar persistencia, concurrencia, recuperación, permisos y compatibilidad.
5. **Rendimiento:** medir rutas calientes y optimizar solo donde haya evidencia.
6. **Revisión final:** revisar diff completo, configuración, documentación y migraciones.
7. **Validación:** builds, comprobaciones automatizadas y finalmente pruebas de servidor.
8. **Preparación de producción:** checklist, artefactos, notas de versión y plan de recuperación.
9. **Consolidación:** integrar ramas/PR y limpiar ramas únicamente después de confirmar que el proyecto está listo y respetando la autorización del propietario.

## 8. Definición de «terminado»

Un bloque solo se marca como terminado cuando:
- Todos sus criterios de aceptación están satisfechos.
- No quedan stubs ni rutas críticas sin implementar dentro del alcance.
- El diff ha sido revisado y no contiene cambios ajenos al bloque.
- La compilación y las comprobaciones aplicables pasan.
- Configuración, permisos y documentación reflejan el comportamiento real.
- Los riesgos que requieren servidor están registrados como pendientes, no ocultos.
- El checkpoint y el estado del proyecto quedan documentados.

Un proyecto solo puede declararse **listo para producción** después de las validaciones de servidor requeridas y la revisión de los riesgos críticos. «Código terminado» y «producción verificada» son estados distintos.

## 9. Cómo evaluar la propuesta del ingeniero

La propuesta del ingeniero debe convertirse en una revisión técnica concreta:

- Pedirle que identifique los cuellos de botella específicos que observa.
- Solicitar ejemplos de tareas que considera innecesariamente largas y el enfoque alternativo.
- Comparar una muestra de tareas equivalentes, con dificultad y aceptación similares.
- Medir tiempo activo, tiempo total, retrabajo y defectos.
- Aceptar mejoras que reduzcan el ciclo sin degradar la calidad.
- Documentar qué cambio de proceso produjo la mejora para repetirlo en otros plugins.

No se exige demostrar 10× en todo el proyecto. Puede haber tareas mecánicas con aceleraciones muy altas y otras —migraciones, concurrencia, economía, persistencia o validación de servidor— cuyo límite real depende de pruebas y análisis.

## 10. Referencias técnicas

- [DORA — métricas de rendimiento de entrega](https://dora.dev/guides/dora-metrics/): cinco métricas actuales, agrupadas en throughput e inestabilidad; recomienda reducir el tamaño de los cambios y medir la mejora de forma continua.
- [Google Research — What Improves Developer Productivity at Google? Code Quality](https://research.google/pubs/what-improves-developer-productivity-at-google-code-quality/): investigación que relaciona productividad percibida con calidad de código, deuda técnica, herramientas, comunicación y claridad de objetivos.
- [GitHub Docs — Control de concurrencia en Actions](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency): explica cómo limitar ejecuciones simultáneas para evitar solapamientos de workflows.
- [GitHub Docs — Límites de Actions](https://docs.github.com/en/actions/reference/limits): límites operativos de concurrencia de runners.

---

**Regla permanente:** avanzar más rápido significa reducir esperas, lotes excesivos, duplicación y retrabajo; nunca saltarse la revisión, ocultar pendientes ni llamar «terminado» a lo que todavía no se ha validado.
