---
tags: [taller, backlog]
---
# Backlog del Taller
Volver a [[Taller/00 Taller (inicio)]] · Orden = valor para el usuario ÷ esfuerzo.

Reordenado el 2026-12-05. Issues abiertos: **0** en M4k0y/taller ni en los repos de las herramientas, así que el orden sale de valor estimado y esfuerzo, no de peticiones.

| # | Idea | Valor | Esfuerzo | Entró | Por qué en este puesto |
|---|---|---|---|---|---|
| 1 | **plantilla-landing** (repo template): landing responsive para negocios locales | Alto | Medio | 2026-12-01 | Sirve directamente a la agencia; reutiliza `marea-web` y `demo-agencia`. Ya es la siguiente en el Log. |
| 2 | **action-enlaces** (GitHub Action): envoltorio de [[Taller/Herramientas/enlaces-rotos]] para `uses:` | Medio | Bajo | 2026-12-01 | Envuelve algo ya publicado y probado; medio día. |
| 3 | **vault-resumen** (script): resumen semanal de un vault de Obsidian (notas nuevas, enlaces rotos, tareas) | Medio | Bajo-medio | 2026-12-01 | Tiene usuario real ya (este vault y esta tarea semanal). |
| 4 | **cotizador-json** (web estática): calculadora de presupuestos configurable con JSON | Medio | Medio | 2026-12-01 | Útil para la agencia, pero depende de cerrar [[Taller/Negocio/Precios y pagos]]. |
| 5 | **issue-plantillas** (generador de `.github/ISSUE_TEMPLATE`) | Bajo | Bajo | 2026-12-01 | Ningún repo propio recibe issues todavía. |

**Ideas sueltas sin especificar** (no entran en el orden hasta tener usuario y versión de un día): traducción al inglés de [[Taller/Herramientas/Dev Hub (app)]]; `--en` en readme-rapido, `--profundidad` en licencia-check y `--todas` en comparador-skills (solo si alguien lo pide).

**Mantenimiento pendiente** (no son herramientas nuevas):
- enlaces-rotos sigue sin `repository` en package.json (anotado el 2026-12-02; comprobado el 2026-12-05).
- Decidir con Álvaro la licencia de los 8 proyectos de `outputs/` sin archivo de licencia (anotado el 2026-12-04).

**Ideas paradas > 3 semanas:** ninguna (todas entraron el 2026-12-01). Si el 2026-12-22 siguen sin empezar las nº 4 y 5, descartarlas o reformularlas.

**Uso real comprobado (2026-12-05, `gh api`):** 0 estrellas, 0 forks, 0 issues y 0 visitas en todos los repos de herramientas. Los clones (17-27 únicos por repo) no cuentan como uso: coinciden con las pruebas de `npx` y con bots que clonan repos nuevos.

## Cómo entra una idea
Debe tener: usuario concreto, problema en una frase, primera versión que se construya en un día. Si no, se queda aquí hasta que lo tenga. Las peticiones de otras personas llegan por issues del repositorio público.
