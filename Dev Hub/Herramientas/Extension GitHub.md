---
tags: [devhub, extension, github]
---
# Extensión «Dev Hub para GitHub»
Volver a [[Dev Hub/00 Cerebro Dev]] · app: [[Dev Hub/Herramientas/App Dev Hub]]

**Qué es:** extensión de navegador (Manifest V3) que añade un botón en cada repo de github.com. Código en `outputs/devhub-github-extension/`; copia para instalar en `~/Desktop/DevHub-Extension`; versión Safari compilada en `~/Applications/DevHubGitHub.app`.

## Qué hace
- **Analiza** el repo con la API pública (2 consultas, caché de 30 min): licencia, actividad, estrellas, archivado, fork, palabras de riesgo, README. Es heurístico, no una auditoría.
- **Copia comandos**: skill → Claude (`npx skills add`), clonar en el PC, `gh repo clone`, instalar dependencias.
- **Abre** fork o github.dev (confirmas tú en GitHub).
- **Guarda** el repo con ♥ / 💡 / ✔ / ✕ y una nota de idea → exporta a la app (Datos → Importar de la extensión).

## Qué NO hace (a propósito)
No ejecuta nada en el PC: el navegador no lo permite y sería peligroso. Copia el comando y lo pegas tú tras leer el repo.

## Instalar
Ver `INSTALAR.md` en la carpeta. Chrome/Brave: Modo desarrollador → Cargar descomprimida. Safari: Permitir extensiones sin firmar (se desactiva al cerrar Safari).

## Ideas siguientes
1. Mostrar el análisis también en los resultados de búsqueda de GitHub.
2. Botón «mandar a mi lista de la app» sin pasar por archivo (requiere un puente local; evaluar el riesgo).
3. Leer el SKILL.md y resumir qué permisos pide antes de instalar.

Estudio relacionado: [[Dev Hub/Estudio GitHub y insignias]]
