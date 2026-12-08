---
tags: [taller, backlog]
---
# Backlog del Taller
Volver a [[Taller/00 Taller (inicio)]] · Orden = valor para el usuario ÷ esfuerzo.

Reordenado el 2026-12-05. Issues abiertos: **0** en M4k0y/taller ni en los repos de las herramientas, así que el orden sale de valor estimado y esfuerzo, no de peticiones.

| # | Idea | Valor | Esfuerzo | Entró | Por qué en este puesto |
|---|---|---|---|---|---|
| 1 | **cotizador-json** (web estática): calculadora de presupuestos configurable con JSON | Medio | Medio | 2026-12-01 | Útil para la agencia, pero depende de cerrar [[Taller/Negocio/Precios y pagos]]. |
| 2 | **issue-plantillas** (generador de `.github/ISSUE_TEMPLATE`) | Bajo | Bajo | 2026-12-01 | Ningún repo propio recibe issues todavía. |

**Ideas sueltas sin especificar** (no entran en el orden hasta tener usuario y versión de un día): traducción al inglés de [[Taller/Herramientas/Dev Hub (app)]]; `--en` en readme-rapido, `--profundidad` en licencia-check y `--todas` en comparador-skills; agrupar rotos por destino en vault-resumen (solo si alguien lo pide).

**Mantenimiento pendiente** (no son herramientas nuevas):
- Decidir con Álvaro si reescribir el historial de M4k0y/devhub (40 commits) y M4k0y/taller (2) cuyo autor lleva un email local con el nombre del Mac o una IP; los commits nuevos ya usan `noreply` (anotado el 2026-12-08). Reescribir obliga a `push --force`: solo con su visto bueno.
- Decidir con Álvaro la licencia de los 8 proyectos de `outputs/` sin archivo de licencia (anotado el 2026-12-04).

**Ideas paradas > 3 semanas:** ninguna (todas entraron el 2026-12-01). Si el 2026-12-22 siguen sin empezar cotizador-json e issue-plantillas, descartarlas o reformularlas.

**Uso real comprobado (2026-12-05, `gh api`):** 0 estrellas, 0 forks, 0 issues y 0 visitas en todos los repos de herramientas. Los clones (17-27 únicos por repo) no cuentan como uso: coinciden con las pruebas de `npx` y con bots que clonan repos nuevos.

**Hecho:** vault-resumen publicada el 2026-12-08 → [[Taller/Herramientas/vault-resumen]]. plantilla-landing publicada el 2026-12-06 → [[Taller/Herramientas/plantilla-landing]]. action-enlaces hecho el 2026-12-07 como Action dentro de [[Taller/Herramientas/enlaces-rotos]] (`uses: M4k0y/enlaces-rotos@v1`), con `--ignorar` y el `repository` que faltaba.

## Cómo entra una idea
Debe tener: usuario concreto, problema en una frase, primera versión que se construya en un día. Si no, se queda aquí hasta que lo tenga. Las peticiones de otras personas llegan por issues del repositorio público.
