---
tags: [devhub, app]
---
# App Dev Hub (doc)
Volver a [[Dev Hub/00 Cerebro Dev]]

**Dónde está:** `~/Desktop/DevHub.html` (copia) · código en `outputs/dev-hub-app/index.html`. Se abre en Safari; los datos se guardan en el navegador (exporta copia desde «Datos»).

## Pestañas
- **Hoy:** racha, progreso, ingresos reales, marcar el día.
- **Ruta:** los 10 bloques de [[Dev Hub/Aprendizaje/Ruta 12 semanas]].
- **Muro:** repos y skills de GitHub por tema (skills de agentes, Obsidian, Actions, CLI, música, webs). Reacciones: me gusta, idea, ya lo tengo, no. Las ideas llevan un cuadro para anotar qué construir.
- **Insignias:** requisitos y plan para las insignias de GitHub, más lo que aprender. Ver [[Dev Hub/Estudio GitHub y insignias]].
- **Herramientas, Diario, Ingresos, Datos.**

## Límites conocidos
- El Muro usa la API pública de GitHub sin token: 60 consultas por hora; guarda 1 hora de caché.
- Filtra palabras de riesgo (crack, exploit kit, stealer...), pero **no** garantiza que un repo sea seguro: se revisa a mano antes de instalar.
- Las skills se instalan con `npx skills add <repo> -g -y`; solo de fuentes oficiales o muy usadas.

## Actualización 1-12-2026 (v2)
- **Cerebro:** muestra lo último de este vault (diario, backlog) y abre las notas en Obsidian. Los datos se inyectan con `outputs/dev-hub-app/build.py`; el navegador no puede leer el vault directamente.
- **Asistente:** abre Claude o ChatGPT con tu contexto escrito (racha, bloque actual, pregunta). Sin claves ni costes. Modo «Alternar» para cuando uno agote su límite. No puedo saber si están disponibles: eliges tú, o alternas.
- **Hoy:** saludo por hora, días estudiados este mes y bloque de Novedades.
- **Automatización diaria (6:30):** tarea `devhub-mejoras-diarias`: hasta 20 mejoras pequeñas y visibles, con `check.sh` (sintaxis + render en Chrome) y commit por tanda; revierte lo que falla; anota todo en Novedades y en el Log. Reconstruye `~/Desktop/DevHub.html` con `build.py`.
- **Propuestas semanales (domingo):** `devhub-mejoras-semanal` añade ideas a [[Dev Hub/Mejoras]].
- Límite: la tarea solo corre con la app de Claude abierta; si estaba cerrada, corre al abrirla.

## Móvil (PWA) y enlace público — 1-12-2026
- Enlace para compartir: https://m4k0y.github.io/devhub/ · código: https://github.com/M4k0y/devhub · QR: `~/Desktop/QR_DevHub.png`.
- **iPhone:** Safari → Compartir → «Añadir a pantalla de inicio». **Android:** menú de Chrome → «Instalar app».
- Funciona sin conexión (service worker, red primero para recibir novedades). Los datos se guardan en el navegador de cada persona.
- La pestaña **Aprender** (lecciones + vídeos verificados con oEmbed) y la barra lateral son de esta versión.
- La tarea diaria `devhub-mejoras-diarias` publica ahora el código fuente al repo (sin datos del vault) si `check.sh` pasa.
- Extensión de GitHub instalada en Brave (comprobado en el perfil de Brave el 1-12-2026).

## App de Mac en el Dock — 1-12-2026
- `~/Applications/Dev Hub.app` (Swift + WebKit, firma local). Carga https://m4k0y.github.io/devhub/ y, sin conexión, la copia `~/Desktop/DevHub.html`. Código en `outputs/dev-hub-mac/main.swift`.
- Anclada al Dock. Copia de seguridad del Dock: `~/Documents/dock.antes_devhub.plist`. Para quitarla: clic derecho en el icono → Opciones → Quitar del Dock.
- Atajos: ⌘R recargar, ⌘L abrir copia local, ⌘F pantalla completa. Los enlaces externos se abren en el navegador.

## Taller y Proyectos con vídeo — 1-12-2026
- Pestaña **Taller**: herramientas que construye Claude (Dev Hub, gh-resumen, enlaces-rotos), botón para pedir una herramienta (issue en https://github.com/M4k0y/taller) y últimos aprendizajes del Taller. Ver [[Taller/00 Taller (inicio)]].
- **Aprender → Proyectos con vídeo:** 26 vídeos verificados con oEmbed en 5 temas (música y audio, IA y agentes, plugins y extensiones, terminal y GitHub, apps de Mac), cada uno con una idea concreta y botón para pedir ayuda a Claude o ChatGPT.
