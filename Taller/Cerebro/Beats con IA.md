---
tags: [taller, cerebro, musica, fl-studio]
---
# Beats con IA (FL Studio MCP) — lo aprendido
Volver a [[Taller/00 Taller (inicio)]] · [[Taller/Cerebro/Aprendizajes]]

## Receta rápida (gasta pocos tokens)
1. **Pide o confirma 3 datos antes de nada:** BPM, tonalidad y duración. Las webs de música (Shazam, Tunebat…) casi nunca los dan para temas underground nuevos; una búsqueda extra no los encuentra.
2. **No busques más de 2 veces.** La primera vez el nombre del artista estaba mal (era Suei, no Sway): ante un nombre dudoso, preguntar una línea cuesta menos que tres búsquedas.
3. **Genera el arreglo como MIDI** con `fl_export_midi` (script reutilizable: `~/.claude/skills/produccion-musical/beat_midi.py`; cambia `BPM`, `S` (secciones en compases), `prog`, `SC`).
4. Cuenta de duración: `compases × 4 × 60 / BPM` = segundos. 124 compases a 140 BPM = 3:32,6.
5. Importar en FL: File → Import → MIDI file, o arrastrar el `.mid` al playlist.

## Lo que el MCP sí y no hace (probado 1-12-2026)
- ✔ Funciona: `fl_ping`, estado del proyecto, mixer, canales, tempo, exportar MIDI.
- ✘ No puede cargar plugins ni instrumentos (la API de FL no lo permite): hay que asignar un instrumento a cada pista a mano.
- ⚠ **Nunca escribir en el proyecto abierto de Álvaro sin avisar**: el 1-12 tenía 129 canales a 165 BPM. Mejor exportar a `.mid` o pedir un proyecto vacío.
- El diálogo «Abrir» de macOS es de otro proceso: sin control de pantalla completa no se puede automatizar, y FL vive en otro Space (`app_bring_to_current_space`). Más barato: dejar el `.mid` en una carpeta fija y pedir que lo arrastre.
- Servidor: `/Volumes/EXT/Sistema/Developer/DevHub-Repos/rosasynthesiz__flstudio-mcp` (registrado como `fl-studio` en Claude Code; tras reiniciar la sesión salen las 96 herramientas).

## Beat de prueba
Carta9 (Suei, ft. Micro TDH, 3:33, álbum canciones de Teselia 2026) → beat propio de 3:32,6: Am–F–C–G, 140 BPM, trap melódico oscuro, estructura intro 8 / verso 16 / pre 8 / estribillo 16 / verso 16 / pre 8 / estribillo 16 / puente 8 / estribillo 16 / outro 12. **BPM y tonalidad son suposiciones**, no datos de la canción. Archivo: `/Volumes/EXT/Música/Beats Claude/beat-inspirado-carta9_140bpm_Am.mid`.

## Para la próxima vez
- Preguntar BPM/key al principio (o pedir que los lea de FL/Tunebat), y no repetir búsquedas.
- Variar de verdad: cambiar progresión, motivo y patrón de hats en cada beat.
- Dejar el `.mid` y un `LEEME` con qué instrumento va en cada pista (808, pad, pluck, lead, FPC).
