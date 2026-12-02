---
tags: [taller, herramienta, cli]
---
# readme-rapido
[[Taller/Catalogo]] · Repo: https://github.com/M4k0y/readme-rapido
- **Problema (una frase):** muchos proyectos pequeños no tienen README y empezar de cero da pereza.
- **Usuario concreto:** quien publica un proyecto Node pequeño en GitHub.
- **Uso (comando de 30 segundos):** `npx github:M4k0y/readme-rapido` dentro del proyecto; `--escribir` lo guarda.
- **Qué NO hace:** no usa IA ni lee el código, no verifica comandos, no entiende monorepos.
- **Especificación:** entrada = carpeta (primer nivel, package.json, remoto de git); salida = README en español por pantalla o archivo; errores = carpeta inexistente, JSON roto, opción desconocida, README ya existente.
- **Estado:** Publicada
- **Enlace:** https://github.com/M4k0y/readme-rapido
- **Pruebas:** 7: CLI normal, sin package.json, privado + pnpm, token en el remoto, formatos de URL, no sobrescribir, errores. Prueba real con enlaces-rotos, dev-hub-app y npx en carpeta limpia.
- **Límites:** comandos solo para proyectos Node; no lee el remoto en worktrees ni submódulos; el resultado es un borrador.
- **Siguiente mejora:** opción `--en` para generarlo en inglés, si alguien la pide.
- **Lección aprendida:** [[Taller/Cerebro/Aprendizajes]]
