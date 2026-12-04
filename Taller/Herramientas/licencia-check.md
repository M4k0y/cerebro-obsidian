---
tags: [taller, herramienta, cli]
---
# licencia-check
[[Taller/Catalogo]] · Repo: https://github.com/M4k0y/licencia-check
- **Problema (una frase):** en una carpeta con muchos proyectos es fácil publicar alguno sin licencia, sin README o con una licencia en package.json distinta de la del archivo.
- **Usuario concreto:** quien tiene varios repos propios en una carpeta (como `outputs/` o `outputs/taller/`) y quiere revisarlos antes de publicar o en CI.
- **Uso (comando de 30 segundos):** `npx github:M4k0y/licencia-check` en la carpeta de proyectos o dentro de uno; `--json` para scripts.
- **Qué NO hace:** no es asesoría legal, no consulta GitHub, no baja más de un nivel, no lee archivos de más de 1 MB.
- **Especificación:** entrada = carpeta (proyecto = tiene `.git` o `package.json`; si no lo es, sus subcarpetas); salida = ✓/!/✗ por proyecto con motivo, o JSON; errores = sin licencia, sin README, README casi vacío, package.json que no coincide o remite a un archivo inexistente, package.json roto; avisos = licencia no reconocida, falta campo `license`, UNLICENSED; códigos 0/1/2.
- **Estado:** Publicada
- **Enlace:** https://github.com/M4k0y/licencia-check
- **Pruebas:** 7 (`node --test`): detección de 14 licencias, expresiones SPDX y formas antiguas de package.json, proyecto correcto, casos límite (doble licencia, UNLICENSED, SEE LICENSE IN, nombre informal «Apache 2.0», README vacío, texto desconocido), errores, CLI con varias carpetas y JSON, errores de uso. Prueba real: `outputs/` (10 proyectos), `outputs/taller/` y los 148 paquetes de `npm` instalados globalmente; `npx` en carpeta limpia.
- **Límites:** reconoce textos por frases clave; una licencia rara sale como aviso.
- **Siguiente mejora:** opción `--profundidad N`, o modo GitHub (`--usuario`) que revise los repos publicados vía API, si alguien lo pide.
- **Resultado real al probarla:** 8 de 10 proyectos de `outputs/` no tienen archivo de licencia (dev-hub-app, taller-web, alvaro-web, demo-agencia, devhub-*, M4k0y). Decidir con Álvaro cuáles llevan MIT.
- **Lección aprendida:** [[Taller/Cerebro/Aprendizajes]]
