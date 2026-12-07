---
tags: [taller, herramienta, cli, actions]
---
# enlaces-rotos
[[Taller/Catalogo]]
- **Problema (una frase):** los README y webs acumulan enlaces rotos y nadie se entera hasta que alguien hace clic.
- **Usuario concreto:** quien mantiene documentación o una web estática en GitHub y quiere que la CI le avise.
- **Uso (comando de 30 segundos):** `npx --yes github:M4k0y/enlaces-rotos .` o, en un workflow, `uses: M4k0y/enlaces-rotos@v1` (con `ruta` e `ignorar` opcionales). Ambos probados el 2026-12-07.
- **Qué NO hace:** enlaces relativos, anclas ni `mailto:`; no ejecuta JavaScript de las páginas.
- **Estado:** Publicada (v0.2.0, etiqueta `v1` para el Action).
- **Enlace:** https://github.com/M4k0y/enlaces-rotos
- **Pruebas:** 8 con `node --test` (extracción, relativos ignorados, 200/404/puerto cerrado con motivo, traducción de errores de red, lista de dominios, dominio y subdominios, «casi iguales» que no deben coincidir, escape de anotaciones) + workflow `Prueba del Action` en GitHub: carpeta buena pasa, carpeta con enlace roto falla con anotación en archivo:línea, y la etiqueta publicada `@v1` funciona desde fuera.
- **Límites:** solo http(s); 10 s por enlace, 6 a la vez; sitios que bloquean bots (LinkedIn y similares) dan falsos rotos → `--ignorar`.
- **Historial:** 2026-12-01 CLI; 2026-12-07 GitHub Action (era «action-enlaces» del backlog), `--ignorar`, anotaciones `::error` dentro de Actions, motivo real de los fallos de red («el dominio no existe», «conexión rechazada») y `repository` en package.json.
- **Siguiente mejora:** solo si alguien lo pide: comprobar anclas `#seccion` de archivos locales.
- **Lección aprendida:** [[Taller/Cerebro/Aprendizajes]] (2026-12-07)
