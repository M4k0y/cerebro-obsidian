---
tags: [dev-hub, instalado, inventario]
---
# Lo que tengo instalado (actualizado 2026-12-01)
Volver a [[Dev Hub/00 Cerebro Dev]] · Se regenera desde Dev Hub → Biblioteca → Mis herramientas.

## Resumen
- Skills: **41** (19 de Anthropic, 3 mías, 14 de Remotion, 5 otras)
- Agentes de Claude Code: **12**
- Plugins de Claude: **1**
- Plugins de Obsidian instalados: **17** (Obsidian en modo restringido: no)

## Skills de Anthropic (instaladas 2026-12-01 con `npx skills add anthropics/skills -g -y`)
Fuente oficial: https://github.com/anthropics/skills. Corren con permisos completos del agente: leer antes de usar.
- **academy-guide** — >
- **algorithmic-art** — Creating algorithmic art using p5.js with seeded randomness and interactive parameter exploration. Use this wh
- **brand-guidelines** — Applies Anthropic's official brand colors and typography to any sort of artifact that may benefit from having 
- **canvas-design** — Create beautiful visual art in .png and .pdf documents using design philosophy. You should use this skill when
- **claude-api** — |-
- **discernment-nudge** — >
- **doc-coauthoring** — Guide users through a structured workflow for co-authoring documentation. Use when user wants to write documen
- **docx** — Use this skill whenever the user wants to create, read, edit, or manipulate Word documents (.docx files) or Wo
- **internal-comms** — A set of resources to help me write all kinds of internal communications, using the formats that my company li
- **mcp-builder** — Guide for creating high-quality MCP (Model Context Protocol) servers that enable LLMs to interact with externa
- **pdf** — Use this skill whenever the user wants to do anything with PDF files. This includes reading or extracting text
- **pptx** — Use this skill any time a .pptx or .potx file is involved in any way — as input, output, or both. This include
- **skill-creator** — Create new skills, modify and improve existing skills, and measure skill performance. Use when users want to c
- **slack-gif-creator** — Knowledge and utilities for creating animated GIFs optimized for Slack. Provides constraints, validation tools
- **template-skill** — Replace with description of the skill and when Claude should use it.
- **theme-factory** — Toolkit for styling artifacts with a theme. These artifacts can be slides, docs, reportings, HTML landing page
- **web-artifacts-builder** — Suite of tools for creating elaborate, multi-component claude.ai HTML artifacts using modern frontend web tech
- **webapp-testing** — Toolkit for interacting with and testing local web applications using Playwright. Supports verifying frontend 
- **xlsx** — Use this skill any time a spreadsheet file is the primary input or output. This means any task where the user 

## Mis skills
- **cerebro** — Segundo cerebro de Álvaro. Úsala cuando mande enlaces (TikTok, Instagram, YouTube, webs), vídeos, imágenes o m
- **edicion-video** — Guía para ayudar a Álvaro a editar vídeo: Premiere Pro, DaVinci Resolve y procesado con ffmpeg (recortar, comp
- **produccion-musical** — Guía para ayudar a Álvaro con producción musical en FL Studio, Ableton, mezcla, arreglo, sound design, teoría 

## Remotion
remotion-best-practices, remotion-captions, remotion-create, remotion-docs, remotion-elements, remotion-interactivity, remotion-license, remotion-maps, remotion-markup, remotion-multimedia, remotion-render, remotion-saas, remotion-studio, remotion-upgrade

## Otras
- **find-skills** — Helps users discover and install agent skills when they ask questions like "how do I do X", "find a skill for 
- **frontend-design** — Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps w
- **graphify** — Use for any question about a codebase, its architecture, file relationships, or project content — especially w
- **obsidian-bases** — Create and edit Obsidian Bases (.base files) with views, filters, formulas, and summaries. Use when working wi
- **obsidian-markdown** — Create and edit Obsidian Flavored Markdown with wikilinks, embeds, callouts, properties, and other Obsidian-sp

## Agentes
- **agencia** — Trabajador de la Agencia de la Sede de Álvaro: busca negocios reales de Cangas y Vigo, prepara demos (webs, ca
- **archivista** — Trabajador del Archivo de la Sede de Álvaro: procesa la Bandeja del Cerebro, ordena el Wiki (sin duplicados ni
- **casa** — Trabajador de Casa de la Sede de Álvaro: menú semanal para 3, lista de la compra con presupuesto, recetas alta
- **contenido** — Trabajador de Contenido y redes de la Sede de Álvaro: ideas, guiones, calendario y edición (ffmpeg, Premiere, 
- **devhub-analista** — Trabajador de Dev Hub: analiza lo que a Álvaro le gusta en Dev Hub (repos, vídeos, skills) y lo convierte en u
- **devhub-constructor** — Trabajador de Dev Hub: convierte una idea marcada en Dev Hub en un prototipo pequeño y funcional.
- **empleo** — Trabajador de Empleo de la Sede de Álvaro: busca y verifica ofertas en Vigo y Cangas, prepara candidaturas (si
- **estudio** — Trabajador del Estudio musical de la Sede de Álvaro: planes para terminar temas, arreglo, mezcla, sound design
- **ideas-dinero** — Propone formas realistas de que Álvaro gane dinero con lo que ya tiene (música, agencia web/NFC para negocios 
- **memoria** — Repasa lo que Álvaro ha hecho con Claude Code en los últimos días y actualiza su memoria (estado actual, decis
- **ocio** — Trabajador de Ocio de la Sede de Álvaro: juegos (rendimiento, mods, compatibilidad), planes y conciertos en Vi
- **organizador** — Ordena las prioridades de Álvaro para la semana a partir de su memoria, pendientes y Cerebro. Úsalo en la revi

## Dónde vive cada cosa
- Skills y agentes: `~/.claude/skills` y `~/.claude/agents` (Mac interno, pesan poco).
- Descargas de Dev Hub: `/Volumes/EXT/Descargas/DevHub` (si el EXT está conectado).
- Repos clonados desde Dev Hub: `/Volumes/EXT/Sistema/Developer/DevHub-Repos`.
- Apps: las pesadas y de uso diario están en `/Applications`; algunas son enlaces a `/Volumes/EXT/Sistema/Aplicaciones`.

## Revisión de FL Studio (2026-12-01)
- `FL Studio 2026.app` v26.1.7 está firmada por Image-Line y notarizada; es un enlace a `/Volumes/EXT/Sistema/Aplicaciones`.
- `codesign` avisa de «sealed resource» solo porque hay archivos añadidos dentro del paquete (`Resources/FL/Factory/...`, muestras WAV del contenido de fábrica). No hay archivos modificados ni binarios cambiados. Parece contenido añadido por la instalación del contenido o de plugins, no manipulación del ejecutable.
- Si FL se abre y carga proyectos con normalidad, no hay nada que hacer. Si quieres una instalación limpia: reinstalar desde image-line.com y mover otra vez al EXT.

## Plugins de Obsidian pendientes (Muro → Me gusta)
git, dataview, smart-connections, copilot, templater, tasks, kanban, day-planner, spaced-repetition, claudian. Para usarlos: Ajustes → Complementos de la comunidad → activar (lo hago yo no: es un ajuste de seguridad tuyo) y abrir cada ficha desde Dev Hub → Biblioteca.
