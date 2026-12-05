---
tags: [taller, cerebro, patrones]
---
# Patrones reutilizables
[[Taller/Cerebro/00 Cerebro del Taller]]

- **Lógica pura + entrada/salida fina:** `src/` con funciones sin efectos; `bin/` solo lee argumentos e imprime. Se prueba la lógica sin red ni disco.
- **Servidor local en el test:** para probar red, levantar un `http.createServer` en el propio test (puerto 0).
- **Caché con caducidad:** guardar `{t, datos}` y reutilizar si `Date.now()-t < límite`.
- **Datos de usuario con exportar/importar:** `localStorage` + botón JSON; evita perderlo todo.
- **Comando para copiar, no para ejecutar:** una herramienta de navegador sugiere el comando; el usuario decide.
- **Marcadores inyectables:** `/*VAULT*/…/*END*/` en un archivo para rellenarlo con un script sin tocar el resto.
- **Comprobador antes de dar por bueno:** `check.sh` (sintaxis + render real) tras cada tanda de cambios.
- **Generar solo lo que tiene evidencia:** si no hay dato, hueco `TODO`; nunca inventar. De fuentes sensibles (git config, scripts) copiar solo lo mínimo.
- **Corpus real gratis:** para probar un analizador de proyectos, ejecutarlo contra `$(npm root -g)/npm/node_modules` (cientos de paquetes reales) y revisar solo los casos raros con `--json` + filtro.
- **Ahorrar cuota de API:** pedir metadatos a la API (2 consultas por repo: repo + árbol recursivo) y los archivos a `raw.githubusercontent.com`, que no gasta consultas. Tope de archivos leídos y aviso «leídas N de M».
