---
tags: [taller, proceso]
---
# Pipeline de una herramienta
[[Taller/00 Taller (inicio)]] · Calidad: [[Taller/Proceso/Checklist de calidad]] · Plantilla: [[Taller/Proceso/Plantilla de herramienta]]

1. **Idea** → entra en [[Taller/Backlog]] con usuario, problema en una frase y versión de un día.
2. **Especificación** (10 líneas): entradas, salidas, errores posibles, qué NO hace. Antes de fijar las salidas, mirar 3+ casos reales (añadido 2026-12-05).
3. **Construcción** en `outputs/taller/<nombre>/`: sin dependencias si es posible; funciones puras separadas de la entrada/salida para poder probarlas.
4. **Pruebas** con `node --test` (o equivalente): caso normal, caso límite, caso de error.
5. **Prueba real**: ejecutarla contra algo de verdad (un repo, un archivo), no solo contra datos inventados.
6. **Documentación**: README con qué hace, cómo usarla en 30 segundos, límites y licencia.
7. **Publicación**: repo público bajo MIT, descripción clara; comprobar que se instala con el comando del README.
8. **Registro**: nota en `Herramientas/`, fila en [[Taller/Catalogo]], lección en [[Taller/Cerebro/Aprendizajes]].
9. **Feedback**: issues, uso real; lo aprendido vuelve al paso 1.
