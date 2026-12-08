---
tags: [taller, cerebro, errores]
---
# Errores a no repetir
[[Taller/Cerebro/00 Cerebro del Taller]]

1. Dar por hecho que una herramienta funciona sin ejecutarla contra un caso real.
2. Escribir un identificador (vídeo, repo, paquete) de memoria sin comprobarlo.
3. Meter rutas o datos personales en algo que se va a publicar.
4. Citar números de la API sin pedirlos de verdad (estrellas, límites).
5. Ampliar el alcance a mitad de una herramienta: se anota en el backlog y se sigue.
6. Prometer ingresos o resultados. Solo se describe lo que hace la herramienta.
7. Patrones de nombre de archivo demasiado amplios (`nombre.*`): cazan archivos que no son lo que buscas. Extensiones concretas y una prueba con un nombre parecido. *Se repitió dos días seguidos* (2026-12-04 `LICENSE.*` cazó `license-checker.js`; 2026-12-05 `endswith('SKILL.md')` contó `docs/CODE_REVIEW_SKILL.md` y copias en `.gemini/`): ahora está en el checklist.
8. Diseñar la salida de una herramienta antes de ver datos reales: la columna estrella puede salir vacía (comparador-skills, 2026-12-05).
9. Probar un caso de error comprobando solo que «hay error»: puede fallar por otro motivo (2026-12-07: el puerto 1 lo bloquea fetch, no estaba «caído»). Afirmar el motivo exacto.
10. Redactar un ejemplo de salida en el README en vez de copiarlo de una ejecución real (2026-12-08, vault-resumen: corregido antes de publicar).
