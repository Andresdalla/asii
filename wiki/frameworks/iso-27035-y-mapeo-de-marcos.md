---
id: aspectos-de-seguridad-informatica/frameworks/iso-27035-y-mapeo-de-marcos
tipo: framework
tema: gestion-de-incidentes
fuentes: [incidentes-clase p.10, incidentes-clase p.11, incidentes-clase p.12]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Framework ISO/IEC 27035 y mapeo entre marcos

ISO/IEC 27035 es la versión auditable del proceso de gestión de incidentes. Junto con CIS, CISA, FIRST y ENISA forma un ecosistema donde cada marco contesta una pregunta distinta, y la clase propone un solo modelo operativo que los mapea a todos.

## Roles

Cada marco responde algo diferente. CIS Control 17: "¿Qué salvaguardas mínimas debe mantener la organización?". CISA Playbooks: "¿Cómo ordenar acciones y decisiones en una respuesta operacional?". FIRST CSIRT 2.1: "¿Qué servicios y resultados debe ofrecer un CSIRT a sus constituyentes?". ENISA: "¿Cómo articular gestión, ejercicios, coordinación y crisis en el contexto europeo?"

## Artefactos

ISO/IEC 27035 "aporta un proceso estructurado y auditable" de cinco pasos: Planificar y preparar ("Política, equipo, plan, capacidades y entrenamiento."), Detectar y reportar, Evaluar y decidir ("Confirmar, categorizar, priorizar, declarar y escalar."), Responder y Aprender ("Revisar, corregir, verificar y mejorar el sistema.").

## Ceremonias

La síntesis de la clase une NIST e ISO en cinco resultados.

| Resultado | NIST CSF 2.0 | ISO/IEC 27035 |
|---|---|---|
| Gobernar y preparar | GV · ID · PR | Planificar y preparar |
| Detectar y evaluar | DE | Detectar/reportar; evaluar/decidir |
| Responder | RS | Responder |
| Recuperar | RC | Responder |
| Mejorar | ID.IM + todas | Aprender |

## Críticas

La tabla es una "Síntesis basada en NIST SP 800-61r3 e ISO/IEC 27035-1:2023" de la propia clase, no un estándar. Sirve para no mantener un proceso distinto por cada marco.

## Relacionado

[[frameworks/nist-800-61r3-y-csf]] · [[practicas/construccion-del-plan-de-respuesta]] · [[comparativas/politica-plan-playbook-y-runbook]]

## Procedencia

- **Roles** — incidentes-clase p.11
- **Artefactos** — incidentes-clase p.10
- **Ceremonias** — incidentes-clase p.12
- **Críticas** — incidentes-clase p.12
