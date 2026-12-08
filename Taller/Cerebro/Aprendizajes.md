---
tags: [taller, cerebro, aprendizajes]
---
# Aprendizajes
[[Taller/Cerebro/00 Cerebro del Taller]] · Formato: `fecha — herramienta — lección — qué hacer distinto`

- 2026-12-01 — extensión de GitHub — Chrome de marca ya ignora `--load-extension`: no se puede instalar por línea de comandos. → Probar la lógica con una página de prueba y dejar la instalación al usuario.
- 2026-12-01 — extensión — En una consola, `"~/ruta"` entre comillas NO expande el `~`. → Generar comandos con `"$HOME/ruta"`.
- 2026-12-01 — extensión y muro — La API pública de GitHub permite 60 consultas/hora. → Caché de 30-60 min y mensaje claro al agotarse.
- 2026-12-01 — extensión — En CSS, una media query puesta antes de la regla base queda anulada. → Poner el modo oscuro al final.
- 2026-12-01 — Dev Hub — El panel de pruebas no deja registrar service workers. → Comprobarlo en Chrome real con depuración remota.
- 2026-12-01 — Dev Hub — Los vídeos de YouTube no se inventan. → Validar cada ID con oEmbed (devuelve título y autor).
- 2026-12-01 — Safari — El convertidor de extensiones genera identificadores de paquete que pueden no coincidir. → Revisar `PRODUCT_BUNDLE_IDENTIFIER` antes de compilar.
- 2026-12-01 — muro — Las búsquedas de GitHub incluyen repos dudosos. → Filtrar palabras de riesgo y recordar que no es una auditoría.
- 2026-12-01 — enlaces-rotos — Algunos servidores rechazan HEAD (403/405). → Reintentar con GET antes de dar el enlace por roto.
- 2026-12-01 Beats con IA: receta y límites del FL Studio MCP → [[Taller/Cerebro/Beats con IA]]
- 2026-12-02 — readme-rapido — Un repo propio ya publicado (enlaces-rotos) no tenía `repository` en package.json: sin leer el remoto de git no salía el comando `npx`. → No dar por hechos los metadatos; usar un segundo origen y probar con repos reales.
- 2026-12-02 — readme-rapido — La URL del remoto en `.git/config` puede llevar un token incrustado. → Extraer solo `usuario/repo` y cubrirlo con una prueba con token falso.
- 2026-12-04 — licencia-check — El patrón de nombre `LICENSE([.-].*)?` daba por licencia un archivo de código como `license-checker.js`; lo destapó una prueba con un nombre parecido. → Limitar los patrones de archivo a extensiones conocidas y probar siempre un «casi igual» que no debe coincidir.
- 2026-12-04 — licencia-check — Con datos inventados todo pasaba; contra 148 paquetes reales de npm aparecieron el campo antiguo `licenses: [{type}]`, nombres informales («Apache 2.0») y licencias no previstas (BlueOak, Artistic). → Probar los analizadores contra un corpus real grande antes de publicar; `$(npm root -g)` sirve y es gratis.
- 2026-12-05 — comparador-skills — La columna estrella («permisos que piden») resultó casi vacía en la realidad: en 3 repos populares solo 1 de 80 skills leídas declara `allowed-tools`. Lo útil era avisar de lo que NO se declara, no listar lo declarado. → Mirar datos reales antes de diseñar la salida, y tratar «campo ausente» como información.
- 2026-12-05 — comparador-skills — El recuento de SKILL.md con un filtro ingenuo (`endswith`) contaba `docs/CODE_REVIEW_SKILL.md` y 67 copias en `.gemini/`. → Coincidencia exacta del nombre de archivo y decidir explícitamente qué carpetas ocultas cuentan (lo mismo que el error nº 7).
- 2026-12-06 — plantilla-landing — Las 8 pruebas pasaron a la primera, pero al abrir la página real el nombre salía dos veces (cabecera y titular) y la frase que vende quedaba pequeña: un fallo de diseño que ninguna prueba unitaria podía ver. → En herramientas que generan algo visual, abrir el resultado en el navegador (escritorio y 375 px) antes de dar por buena la salida, y convertir lo que se vea en una prueba.
- 2026-12-06 — plantilla-landing — En un generador de HTML hay tres sitios distintos donde un dato del usuario puede romper la página: texto (escapar), enlaces (`javascript:`) y el JSON-LD dentro de `<script>` (un `</script>` lo cierra aunque esté entre comillas). → Probar los tres por separado; escapar `<` como `\u003c` en JSON incrustado.
- 2026-12-07 — enlaces-rotos (Action) — `fetch` de Node solo dice «fetch failed»; el motivo está en `e.cause.code` (ENOTFOUND, ECONNREFUSED). Y sorpresa: los puertos 1 y 9 los bloquea el propio fetch («bad port»), así que la prueba antigua de «servidor caído» pasaba por un motivo distinto del que creía probar. → Afirmar el motivo exacto del error en las pruebas, no solo «hay error»; para un enlace roto seguro usar el dominio reservado `.invalid` y para un puerto cerrado, abrir y cerrar uno con puerto 0.
- 2026-12-07 — enlaces-rotos (Action) — Un Action solo se prueba de verdad en GitHub: `uses: ./` en un workflow del propio repo, un paso con `continue-on-error` + comprobar `steps.X.outcome == 'failure'`, y un segundo job con la etiqueta publicada (`@v1`). La primera ejecución destapó además un aviso de Node 20 obsoleto en `actions/checkout@v4`. → Para cualquier Action: workflow de autoprueba con caso que pasa, caso que falla y etiqueta publicada; leer las anotaciones del run, no solo el ✓.

- 2026-12-08 — vault-resumen — En vaults reales un «enlace roto» no siempre es un error: en el vault de kepano 62 de 209 enlaces apuntan a notas que no existen *a propósito* (categorías en el frontmatter, como etiquetas), y en la ayuda oficial de Obsidian los `[[Example]]` de ejemplo son rotos de verdad. Además, sin índice por nombre, resolver 62.000 enlaces contra 6.500 notas era cuadrático. → Antes de llamar «error» a algo, mirar si en datos reales hay usos intencionados y escribirlo en Límites; indexar por nombre de archivo desde el principio y medir con el corpus grande.
- 2026-12-08 — vault-resumen — Escribí en el README un ejemplo de salida «verosímil» que no venía de ninguna ejecución. → Los ejemplos del README se copian de una ejecución real (y se dice contra qué), nunca se redactan.
- 2026-12-08 — vault-resumen — Una prueba falló porque conté mal las líneas a mano, no por el código. → Cuando una prueba falla, comprobar primero si la expectativa es correcta antes de tocar la lógica.

## Resumen 2026-12-05
- **Aprendido:** los datos reales cambian el diseño (licencia-check con 148 paquetes, comparador-skills con 80 skills); pasa a [[Taller/Cerebro/Patrones]] y al [[Taller/Proceso/Checklist de calidad]] junto con «el campo ausente es información».
- **Repetido:** patrones de nombre de archivo demasiado amplios dos días seguidos (error nº 7); ahora hay una casilla con prueba «casi igual» y carpetas ocultas decididas.
- **Descartado:** nada aún; ninguna idea lleva más de 3 semanas. issue-plantillas baja al último puesto porque ningún repo recibe issues.
- **Datos insuficientes:** 0 issues, 0 estrellas y 0 visitas en todas las herramientas; los clones son pruebas propias y bots. No hay uso real que medir todavía.
- **Semana que viene:** plantilla-landing (nº 1), action-enlaces (rápida), arreglar `repository` en enlaces-rotos y decidir licencias con Álvaro.
