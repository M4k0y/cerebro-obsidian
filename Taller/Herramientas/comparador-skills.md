---
tags: [taller, herramienta, cli]
---
# comparador-skills
[[Taller/Catalogo]] · Repo: https://github.com/M4k0y/comparador-skills
- **Problema (una frase):** antes de instalar skills de un repo ajeno no es fácil ver de un vistazo su licencia, si está vivo y qué permisos piden sus skills.
- **Usuario concreto:** quien usa Claude Code y duda entre dos o tres repos de skills (como los que aparecen en Dev Hub).
- **Uso (comando de 30 segundos):** `npx github:M4k0y/comparador-skills anthropics/skills Jeffallan/claude-skills`; `--json` para scripts.
- **Qué NO hace:** no es una auditoría de seguridad, no lee el código de los scripts ni el cuerpo de las skills, no lee más de 30 SKILL.md por repo, solo repos públicos.
- **Especificación:** entrada = 2-4 repos (`usuario/repo` o URL); salida = tabla lado a lado (licencia, estrellas, issues, último cambio, archivado, nº de skills, skills sin `allowed-tools`, herramientas pedidas, acceso extra —comandos, archivos, red—, scripts) + avisos, o JSON; errores = repo inexistente, límite de API con hora de reinicio, sin conexión, uso incorrecto; códigos 0/1/2. 2 consultas a la API por repo; SKILL.md por raw.
- **Estado:** Publicada
- **Enlace:** https://github.com/M4k0y/comparador-skills
- **Pruebas:** 7 (`node --test`): parseo de repos y URLs, frontmatter con CRLF/listas/comillas, `allowed-tools` con comas, espacios, corchetes y `Bash(...)` con espacios dentro, nombres parecidos (`MY_SKILL.md`, `SKILL.md.bak`, `docs/CODE_REVIEW_SKILL.md`), carpetas ocultas, repo viejo/archivado/sin licencia, CLI completo contra servidor local (rama con `/`, tope de 30, token que no se imprime), errores (404, límite, 500, sin red, uso). Prueba real: anthropics/skills, Jeffallan/claude-skills y alirezarezvani/claude-skills sin token; comprobado a mano que Jeffallan solo tiene 1 de 30 skills con `allowed-tools` (`Read Grep Glob`). `npx` en carpeta limpia.
- **Límites:** muestra de 30 skills por orden alfabético; ignora carpetas ocultas salvo `.claude/`; árbol truncado en repos enormes (se avisa); 60 consultas/hora sin token.
- **Siguiente mejora:** opción `--todas` para leer todas las SKILL.md (cuidando el tiempo), o leer los scripts en busca de `curl | sh` y similares, si alguien lo pide.
- **Resultado real al probarla:** en los 3 repos casi ninguna skill declara `allowed-tools` (0/20, 1/30, 0/30): la columna de permisos dice sobre todo «sin restricción». anthropics/skills no tiene licencia a nivel de repo (cada skill remite a su LICENSE.txt).
- **Lección aprendida:** [[Taller/Cerebro/Aprendizajes]]
