---
tags: [taller, herramienta]
---
# vault-resumen
[[Taller/Catalogo]]
- **Problema (una frase):** saber qué ha cambiado en un vault de Obsidian durante la semana (y qué se ha roto) exige revisar nota a nota; con un comando sale un resumen en Markdown.
- **Usuario concreto:** este vault y la tarea semanal `taller-cerebro`; cualquiera con un vault de Obsidian.
- **Uso (comando de 30 segundos):** dentro del vault, `npx github:M4k0y/vault-resumen` (o `> "Resumen semanal.md"` para guardarlo como nota).
- **Qué NO hace:** comprobar encabezados/bloques (`#Sección`), enlaces Markdown `[](x.md)` (eso es [[Taller/Herramientas/enlaces-rotos]]), modificar el vault.
- **Estado:** Publicada (2026-12-08)
- **Enlace:** https://github.com/M4k0y/vault-resumen
- **Pruebas:** 9 (`node --test`): enlaces con alias/encabezado/bloque/incrustados/`\|`; enlaces y tareas dentro de código y `%% %%` ignorados; tareas y «casi iguales» (`- [[`, `-[ ]`, `- []`); resolución como Obsidian con nombres casi iguales (`Notas`, `Nota.md.bak`, `foto` sin extensión); nuevas/modificadas/huérfanas; creación no fiable; formato y `--max`; error de `--dias`; CLI con carpeta `.obsidian` ignorada y códigos 0/2.
- **Prueba real:** este vault (60 notas, 193 enlaces, 0 rotos, 44 tareas, 3 huérfanas: comprobado a mano con grep/find); ayuda oficial de Obsidian en español (181 notas, 9 rotos reales revisados); vault de kepano (62 «rotos» que son categorías a propósito); ayuda completa (6.557 notas, 62.024 enlaces) en ~3,7 s.
- **Límites:** fechas del sistema de archivos (avisa si todas coinciden); enlaces a notas aún no creadas cuentan como rotos; no mira carpetas ocultas ni notas > 2 MB.
- **Siguiente mejora:** agrupar rotos por destino (`[[Actors]]` ×12) para separar placeholders a propósito de errores; solo si se usa en la revisión semanal.
- **Lección aprendida:** [[Taller/Cerebro/Aprendizajes]] (2026-12-08)
