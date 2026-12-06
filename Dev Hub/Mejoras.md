---
tags: [devhub, mejoras, backlog]
---
# Mejoras del Dev Hub (backlog vivo)
Volver a [[Dev Hub/00 Cerebro Dev]]

Prioridad = valor para Álvaro ÷ esfuerzo. Hecho = comprobado.

## Hecho (1-12-2026)
- [x] App con Hoy, Ruta, Muro, Insignias, Herramientas, Diario, Ingresos, Datos → [[Dev Hub/Herramientas/App Dev Hub]]
- [x] Extensión: análisis del repo, comandos para copiar, guardar con reacciones → [[Dev Hub/Herramientas/Extension GitHub]]
- [x] Extensión: lectura de SKILL.md con avisos (curl | sh, sudo, credenciales...) y resumen en Markdown para Obsidian
- [x] App: importar lo guardado desde la extensión
- [x] CLI `gh-resumen` con 4 tests, publicado en https://github.com/M4k0y/gh-resumen (1-12-2026)
- [x] Licencia MIT añadida a `aprendiendo-js`
- [x] CLI `gh-resumen` (detalle anterior): → [[Dev Hub/Herramientas/Ideas de herramientas]]

## Siguiente (ordenado)
_Reordenado el 2026-12-06: lo que desbloquea el uso real va primero (ver Propuestas 2026-12-06)._
1. **Pausar las mejoras automáticas hasta resolver el ejercicio 3** (propuesta A).
2. **Arreglar los 2 bugs anotados** (fecha UTC en la app; URLs que `gh-resumen` no acepta).
3. **Archivo de uso local** para que esta revisión mida algo real (propuesta B).
4. **Tarjeta «Ejercicio pendiente» en Hoy** (propuesta C).
5. **Notificación del sistema a las 17:00** (hoy solo hay aviso dentro de la app, desde el 4-12).
6. **Extensión en la lista de resultados** de GitHub (mini veredicto por repo). Más frágil: depende del HTML de GitHub.
7. **Puente local app ↔ extensión** sin pasar por archivo (requiere servidor local; valorar riesgo antes).

Movidos fuera de «Siguiente» porque el Log dice que ya están construidos (no comprobado que se usen):
- Muro con ranking propio → orden por afinidad con tus ♥ (4-12) y ocultar autores (5-12).
- Comparador de skills → comparar dos repos en el Muro (5-12) y `comparador-skills` en el Taller (5-12).
- Exportar el Diario a Markdown → Diario con Markdown (2-12) y resumen semanal en Markdown (6-12).

## Lo que mide si una mejora vale la pena
¿Lo usé esta semana? ¿Me ahorró tiempo o evitó instalar algo dudoso? Si no, se baja de prioridad.

## Propuestas 2026-12-06
Revisión automática semanal. Solo lectura del código; no se ha cambiado nada fuera de este archivo.

### Qué dicen los datos de uso
- **Racha y días marcados: sin datos.** Viven en el `localStorage` de la app y esta revisión no puede leerlos. No hay forma de saber si la racha es 0 o 5.
- **Log diario:** las 24 entradas del 1 al 6-12 son de construcción (77 mejoras de la app en 4 días, 6 herramientas del Taller, 4 ejercicios creados). Ninguna dice «usé X» o «resolví Y».
- **Ejercicios de `aprendiendo-js`: 3, 4, 5 y 6 sin resolver.** Comprobado hoy: cada archivo conserva sus 4 `TODO` y el primer test falla con `undefined`. Los commits de esas fechas solo crean los ejercicios.
- **Único rastro de uso posible:** `Makoy/sede/cola-devhub.json` (3-12, 04:07) con 15 repos del Muro enviados a la Sede y una entrada `prueba:1`. Por la hora y la prueba, no se puede confirmar que lo hiciera Álvaro y no una sesión automática.
- Conclusión: el Dev Hub crece mucho más rápido de lo que se usa. Las propuestas van a cerrar ese hueco, no a añadir pantallas.

### A. Pausar las mejoras automáticas hasta que el ejercicio 3 dé 5 OK
- **Problema real:** cada día se añaden 16-24 funciones y otro ejercicio, mientras los 4 anteriores siguen sin tocar. La cola de pendientes crece sola y cada visita a la app tiene más cosas nuevas que mirar en lugar de una tarea.
- **Qué hacer:** añadir al prompt de la tarea diaria de mejoras (y a la del ejercicio diario) una condición: si `node ejercicios/2026-12-01-tracklist-arrays.js` no da 5 OK, no añadir funciones ni ejercicios nuevos; solo arreglar bugs y dejar una línea en el Log diciendo «pausado».
- **Esfuerzo:** 10 min (editar dos prompts de tareas programadas).
- **Riesgos:** ninguno técnico. Puede sentirse como frenar; se reanuda en cuanto pase el test.

### B. Archivo de uso local (`uso-devhub.json`, solo contadores)
- **Problema real:** esta revisión semanal no puede medir racha, pomodoros ni ejercicios, así que el criterio «¿lo usé esta semana?» no se puede aplicar.
- **Qué hacer:** la app de Mac escribe al marcar el día un JSON con contadores por fecha (días marcados, pomodoros, ejercicios hechos, entradas del diario; sin el texto del diario) en `alvaro-vault/Dev Hub/`. La revisión lo lee.
- **Esfuerzo:** 45-60 min (puente pywebview → archivo; en la versión web/PWA no aplica).
- **Riesgos:** escribir en disco desde la app (limitar a esa ruta y a ese archivo); que se desincronice si se usa la PWA del móvil en vez de la de Mac.

### C. Tarjeta «Ejercicio pendiente» en Hoy
- **Problema real:** el botón «Ejercicio hecho» suma sin comprobar nada y Hoy no dice cuál toca. Los ejercicios se acumulan en el repo sin que la app los muestre.
- **Qué hacer:** una tarjeta arriba en Hoy con el ejercicio más antiguo sin resolver (lista fija en la app, que actualiza la tarea del ejercicio diario), su comando para copiar (`node ejercicios/…`) y el número de OK que debe salir. Se marca hecho solo desde ahí.
- **Esfuerzo:** 30-45 min.
- **Riesgos:** si la tarea diaria no actualiza la lista, la tarjeta queda desfasada; la app no puede ejecutar `node` por sí misma, así que sigue siendo autodeclarado.

### Bugs encontrados
**Bug 1 — La app usa la fecha UTC: entre las 00:00 y la 01:00 (las 02:00 en verano) marca el día anterior.**
`dev-hub-app/index.html:260` → `today()` es `new Date().toISOString().slice(0,10)`. Lo mismo en racha, mapa de calor, pomodoros, quiz y diario.
- Reproducir: con el Mac en hora de Madrid, abrir la app a las 00:30 del día X y marcar el día. Se guarda en X-1. A la mañana siguiente Hoy dice que no has marcado hoy y el aviso de las 17:00 salta aunque hayas trabajado. Comprobado con `TZ=Europe/Madrid`: el 7-12 a las 00:30 `today()` devuelve `2026-12-06`.
- Arreglo sugerido: fecha local (`getFullYear/getMonth/getDate`) en un único helper usado en todas partes. Cuidado al migrar: no tocar las fechas ya guardadas.

**Bug 2 — `gh-resumen` rechaza URLs de GitHub corrientes.**
`gh-resumen/src/summary.js` → `parseRepo` solo acepta `usuario/repo` o `https://github.com/usuario/repo`.
- Reproducir: `node bin/gh-resumen.js https://github.com/M4k0y/gh-resumen/tree/main` o `node bin/gh-resumen.js github.com/M4k0y/gh-resumen` → sale el mensaje de uso con código 2. Comprobado: `parseRepo` devuelve `null` en ambos casos.
- Arreglo sugerido: aceptar el esquema opcional y descartar lo que venga después de `usuario/repo` (`/tree/…`, `/blob/…`, `?…`, `#…`); añadir 2 tests.

