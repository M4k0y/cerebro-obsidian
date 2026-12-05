---
tags: [taller, proceso, calidad]
---
# Checklist de calidad (antes de publicar)
[[Taller/Proceso/Pipeline de una herramienta]]

- [ ] Resuelve un problema concreto y el README lo dice en la primera línea.
- [ ] Las pruebas pasan y cubren caso normal, límite y error.
- [ ] Probada contra un caso real y el resultado se ha leído.
- [ ] La salida se decidió después de mirar 3+ casos reales, y los campos ausentes tienen un aviso (2026-12-05, patrón repetido en licencia-check y comparador-skills).
- [ ] Cada patrón de nombre de archivo tiene una prueba con un nombre «casi igual» que no debe coincidir, y está decidido qué carpetas ocultas cuentan (2026-12-05, error nº 7 repetido).
- [ ] No hay claves, tokens, rutas personales ni datos privados en el código ni en el historial.
- [ ] Licencia MIT incluida.
- [ ] El comando del README funciona copiado tal cual en un directorio limpio.
- [ ] Los límites están escritos (qué no hace, cuotas, versiones).
- [ ] Mensajes de error claros, en el idioma del usuario.
- [ ] Ninguna afirmación sin comprobar (rendimiento, seguridad, compatibilidad).
- [ ] Nota en el Taller, fila en el catálogo y lección anotada.
