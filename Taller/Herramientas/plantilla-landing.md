---
tags: [taller, herramienta]
---
# plantilla-landing
[[Taller/Catalogo]]
- **Problema (una frase):** montar la landing de un negocio local lleva horas de copiar y pegar HTML; con un `negocio.json` sale en un segundo y con los datos revisados.
- **Usuario concreto:** Álvaro para la agencia (demos y primeras webs de negocios locales); cualquiera que haga webs sencillas para negocios.
- **Uso (comando de 30 segundos):** `npx github:M4k0y/plantilla-landing --ejemplo > negocio.json` y luego `npx github:M4k0y/plantilla-landing negocio.json` → `landing/index.html`.
- **Qué NO hace:** formularios, imágenes, carta/menú, alojamiento, comprobar que los datos del negocio sean ciertos.
- **Estado:** Publicada (2026-12-06)
- **Enlace:** https://github.com/M4k0y/plantilla-landing
- **Pruebas:** 9 (`node --test`): ejemplo completo, teléfonos/WhatsApp, página mínima con avisos, campos «casi iguales» (`telefonos`, `servicio`) avisados como errata, escape de HTML y bloqueo de `javascript:`/`data:`, JSON-LD que no cierra `<script>`, errores de datos, contraste WCAG, CLI (no pisa un index.html ajeno, códigos 0/1/2).
- **Prueba real:** demo Bruma (ficticia, `demo-agencia`) regenerada desde JSON; revisada en navegador a 800 px y 375 px (sin scroll horizontal, JSON-LD válido, enlaces wa.me/mailto correctos).
- **Límites:** una página; solo enlaces http(s); `color-mix()` exige navegadores de 2023+; texto plano (sin HTML en campos).
- **Siguiente mejora:** sección opcional de carta/menú (enlazaría con las cartas digitales de la agencia) e imagen de portada; solo si se usa con un negocio de verdad.
- **Lección aprendida:** [[Taller/Cerebro/Aprendizajes]] (2026-12-06)
