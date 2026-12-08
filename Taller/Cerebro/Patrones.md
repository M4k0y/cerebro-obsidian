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
- **Mirar datos reales antes de fijar la salida** (añadido 2026-12-05): leer 3+ casos reales y solo entonces decidir columnas y avisos. Ej.: en comparador-skills la columna «permisos» salía casi vacía (1 de 80 skills declara `allowed-tools`); en licencia-check aparecieron formatos antiguos de package.json que los datos inventados no tenían.
- **El campo ausente es información** (añadido 2026-12-05): avisar de lo que falta en vez de listar solo lo que hay. Ej.: «skills sin `allowed-tools`»; package.json sin `repository` → se busca un segundo origen (remoto de git) en readme-rapido.
- **Ahorrar cuota de API:** pedir metadatos a la API (2 consultas por repo: repo + árbol recursivo) y los archivos a `raw.githubusercontent.com`, que no gasta consultas. Tope de archivos leídos y aviso «leídas N de M».
- **Mirar lo que se genera** (añadido 2026-12-06): si la herramienta produce algo visual (HTML, imagen), abrirlo en el navegador a escritorio y 375 px y comprobar `scrollWidth == innerWidth`. Lo que falle se convierte en prueba (plantilla-landing: titular duplicado).
- **No pisar lo ajeno:** un generador marca su salida (`<meta name="generator">`) y se niega a sobrescribir un archivo sin esa marca salvo con `--forzar`.
- **Autoprueba de un GitHub Action** (añadido 2026-12-07): `.github/workflows/` del propio repo con `uses: ./` sobre una carpeta que debe pasar, otra que debe fallar (`continue-on-error` + `test "${{ steps.X.outcome }}" = failure`) y un job con la etiqueta publicada. Entradas del Action a variables `env:`, nunca `${{ inputs.x }}` dentro de `run:` (inyección de shell).
- **Errores de red legibles:** traducir `e.cause.code` a una frase («el dominio no existe») y conservar el código si no está en la tabla.
- **Índice por nombre para resolver enlaces** (añadido 2026-12-08): `Map(nombreFinal → rutas)` y luego comparar ruta exacta o sufijo `/destino`; evita recorrer todas las notas por cada enlace (vault-resumen: 62.000 enlaces × 6.500 notas en ~3,7 s).
- **Corpus de vaults gratis:** `git clone --depth 1` de `obsidianmd/obsidian-help` (miles de notas, todos los tipos de enlace, varios idiomas) y `kepano/kepano-obsidian` (enlaces en frontmatter, `.base`).
