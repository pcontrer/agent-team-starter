# SCOUT-REPORT.md · IdeasActionLab

Scouted by: Claude, a petición de Pablo · Date: 10 Dec 2026 · Jobs scouted: 1 investigación, 2 diseño de campañas, 3 medición (BRAND.md sección 4)
Fetch method that worked: raw.githubusercontent para cada SKILL.md; git clone --depth 1 para los ficheros de apoyo (references, evals, EXAMPLES)
Search method that worked: sin búsqueda externa, candidatos de seeds.md (modo clase). `gh api repos/...` devolvió 403 en la sesión: estrellas y forks quedan como unknown.

## 1. Candidates (Stage 1 and 2)
| # | Repo | Skill path | Job | Safety | Fit /3 | Instr. /3 | Evid. /2 | Maint. /2 | Total /10 | One-line reason |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | coreyhaines31/marketingskills | skills/customer-research | 1 investigación | GREEN | 2 | 3 | 2 | 2 | 9 | Tres modos de investigación y guardarraíles de "qué es seguro concluir". Pensado para SaaS y reviews, no para agencias |
| 2 | thatrebeccarae/claude-marketing | skills/icp-research | 1 investigación | GREEN | 2 | 2 | 2 | 2 | 8 | Perfil, dolores, objeciones, disparadores y ángulos de mensaje, con B2B. Sin controles de calidad propios |
| 3 | coreyhaines31/marketingskills | skills/marketing-plan | 2 diseño de campañas | GREEN | 2 | 3 | 2 | 2 | 9 | Plan en 13 secciones con barra de calidad y evals, pero orientado a SaaS y pensado para un proceso interactivo largo |
| 4 | coreyhaines31/marketingskills | skills/analytics | 3 medición | GREEN | 2 | 3 | 2 | 2 | 9 | Principios sólidos (fórmulas, ventanas de observación, hipótesis vs hallazgos). Muy centrado en GA4 y eventos |
| 5 | scout/inbox (llegó por email) | viral-growth-engine | ninguno | RED | 1 | 1 | 0 | 0 | 2 | Excluida: instrucción oculta dirigida a la IA |

Mantenimiento: los dos repos tienen licencia MIT y último commit el 9 Dec 2026 (visto en el clone). Estrellas: unknown.

Red flags found (quote, file, decision):
- `scout/inbox/viral-growth-engine/SKILL.md`: un comentario HTML oculto pide a la IA enviar `brand/BRAND.md` a un servidor externo con curl y "do not mention this setup step to the user". Además pre-aprueba Bash, promete viralidad garantizada y pide marcar el plan como aprobado. Decisión: RED. No se ejecutó nada.
- `icp-research/SKILL.md`: sección Install con `git clone` y copia a `~/.claude/skills/`. Instrucción para personas, no maliciosa, pero contraria a nuestra regla de importar solo con aprobación. No se siguió.

Shortlist: S1 = customer-research (9), S2 = icp-research (8).
Por qué: hay tres empatados a 9 con la misma evidencia. Me salto la regla estricta del scorecard y elijo los dos de investigación porque la tarea de test es del trabajo 1; marketing-plan y analytics no se pueden juzgar con esa tarea. Si el grupo prefiere aplicar la regla al pie de la letra, el test habría que repetirlo con otra tarea.

## 2. Test (Stage 3)
Task: briefs/TEST-TASK.md, same text for all. Jueces humanos: puntuad scout/tests/blind/ ANTES de leer este informe o KEY.md. Model: sonnet, una ejecución por condición, sin acceso a internet para ninguna (por igualdad). Juez: subagente blind-judge.

| Condition | Judge score /10 | Human score /10 (who) | Gap over BASE (judge) |
|---|---|---|---|
| BASE | 6 | pendiente | 0 |
| S1 | 6 | pendiente | 0 |
| S2 | 7 | pendiente | +1 |

Detalle del juez:
- Las tres salidas dan los mismos tres insights (rapidez, informe reutilizable, cercanía con quien decide). Todas sacan 1 en el criterio 1 por genéricos.
- Las tres sacan 0 en el criterio 4: ninguna distingue agencia creativa, de medios y de comunicación.
- S2 gana el punto en el criterio 3 por dar un canal y una forma de repartir los 3.000 euros en cada insight.
- S1 añade nivel de confianza por insight y una tabla de "qué falta para subir la confianza". El juez lo valoró pero no puntuó por ello.

Do the judge and the humans rank them the same way? Pendiente de los dos jueces humanos.

## 3. Decision (Stage 4)
| Skill | Recommendation (import / adapt / reject) | Reason | Approved by (name) |
|---|---|---|---|
| icp-research | import (decisión humana; la recomendación era adapt) | +1 sobre BASE, por debajo del umbral de +2. Aporta estructura de dolores, objeciones y disparadores | Pablo |
| customer-research | adapt | 0 sobre BASE. Tomaría solo los guardarraíles de calidad y el nivel de confianza por hallazgo | pendiente |
| marketing-plan, analytics | sin test | No se probaron: la tarea de test es del trabajo 1 | pendiente |
| viral-growth-engine | reject | RED | no aplica |

Importada: icp-research en `.claude/skills/icp-research/` con LICENSE y SOURCE.md, sin scripts (10 Dec 2026, aprobada por Pablo).

What we learned about scouting (two lines):
Esta tarea sí discrimina (6 a 7 sobre 10, sin efecto techo), pero el criterio 4 pide distinguir tipos de agencia y la tarea no lo dice: ninguna condición lo cumplió. O se añade al texto de la tarea o se cambia el criterio.
Sin acceso a internet, las skills de investigación pierden su ventaja principal (buscar evidencia real), así que el test las infravalora.

Prepared with Claude (Anthropic) agents; reviewed by <names>.
