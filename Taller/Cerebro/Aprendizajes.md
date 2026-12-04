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
