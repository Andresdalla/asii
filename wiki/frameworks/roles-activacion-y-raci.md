---
id: aspectos-de-seguridad-informatica/frameworks/roles-activacion-y-raci
tipo: framework
tema: continuidad-del-negocio
fuentes: [bcp-drp-clase p.34, bcp-drp-clase p.35, bcp-drp-clase p.36]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Framework de roles, activación y RACI en continuidad

Un plan sin dueños no se ejecuta. La clase fija tres niveles de conducción, una matriz de decisiones críticas y los gatillos para activar, y juntos definen quién decide, cuándo y con qué ritmo.

## Roles

"Tres niveles de conducción mantienen foco y autoridad".

| Nivel | Rol y responsabilidad |
|---|---|
| Estratégico | Crisis Management Team: "prioridades empresariales, riesgo, recursos, reputación y partes interesadas." |
| Táctico | Líder de continuidad: "objetivos, coordinación BCP/DRP, SITREP, escalamiento y decisiones interárea." |
| Operativo | Dueños de BCP y líder DRP: "procedimientos, evidencias, bloqueos, validaciones y reportes." |

## Artefactos

La matriz RACI cubre solo "decisiones con costo o irreversibilidad". Ejemplo de la fuente: para declarar BCP aprueba el líder de continuidad, ejecuta el dueño del servicio y asesoran crisis y legal. Para activar DRP o failover aprueba el dueño del servicio, ejecuta el líder DRP y asesoran seguridad y arquitectura.

## Ceremonias

La activación va por gatillos y ritmo de control: "Activar temprano permite ajustar sin perder control". Los gatillos son servicio bajo nivel mínimo, pronóstico que supera el RTO, pérdida de sede o tercero, datos no confiables, riesgo a personas y umbral contractual o regulatorio. El ritmo incluye hora cero y líder, objetivo del período, hechos, impacto y pronóstico, decisiones y bloqueos, próxima actualización y criterio de escalamiento.

## Críticas

Si la RACI no cubre las decisiones irreversibles, nadie las toma a tiempo; si se activa tarde, el pronóstico ya superó el RTO. La fuente prefiere activar temprano y ajustar, no esperar certeza.

## Relacionado

[[comparativas/bcp-drp-incidentes-y-crisis]] · [[modelos/secuencia-de-recuperacion-drp]] · [[practicas/ejercicios-y-pruebas-de-continuidad]]

## Procedencia

- **Roles** — bcp-drp-clase p.34
- **Artefactos** — bcp-drp-clase p.35 · incluye comentario del sistema
- **Ceremonias** — bcp-drp-clase p.36
- **Críticas** — bcp-drp-clase p.36 · incluye comentario del sistema
