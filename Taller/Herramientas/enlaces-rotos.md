---
tags: [taller, herramienta, cli, actions]
---
# enlaces-rotos
[[Taller/Catalogo]] · Repo: https://github.com/M4k0y/enlaces-rotos
- **Problema:** los README y webs acumulan enlaces rotos y nadie se entera.
- **Usuario:** quien mantiene documentación o una web estática.
- **Uso:** `npx github:M4k0y/enlaces-rotos ./docs` (probado). Sale con código 1 si hay rotos, así sirve en CI. Ejemplo de workflow en el README.
- **Estado:** publicada; 3 tests (extracción, relativos ignorados, 200/404/servidor caído).
- **Límites:** solo http(s); no ejecuta JavaScript de las páginas; algunos sitios bloquean HEAD (se reintenta con GET).
- **Siguiente:** [[Taller/Backlog]] (action-enlaces), un Action reutilizable; opción de ignorar dominios.
