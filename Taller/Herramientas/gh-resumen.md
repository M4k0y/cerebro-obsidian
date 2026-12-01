---
tags: [taller, herramienta, cli]
---
# gh-resumen
[[Taller/Catalogo]] · Repo: https://github.com/M4k0y/gh-resumen
- **Problema:** saber en 10 segundos si un repo está vivo, tiene licencia y qué lenguajes usa, sin abrir el navegador.
- **Usuario:** quien evalúa un repo antes de usarlo.
- **Uso:** `node bin/gh-resumen.js usuario/repo` (o `--json`). Node 18+. API pública, 60 consultas/hora.
- **Estado:** publicada; 4 tests; probada contra un repo real.
- **Siguiente:** release v0.1.0, captura en el README, publicar en npm si hay demanda.
- **Aprendizaje asociado:** [[Taller/Cerebro/Aprendizajes]] (límite de la API, avisos sin juicio).
