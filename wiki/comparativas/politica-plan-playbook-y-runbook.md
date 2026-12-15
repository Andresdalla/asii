---
id: aspectos-de-seguridad-informatica/comparativas/politica-plan-playbook-y-runbook
tipo: comparativa
tema: gestion-de-incidentes
fuentes: [incidentes-clase p.13, incidentes-clase p.41, incidentes-clase p.46]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Política vs plan vs playbook vs runbook

La documentación de respuesta se organiza en capas, y cada una decide a un nivel distinto. Confundirlas produce manuales gigantes que nadie puede usar a las 3 de la mañana.

## Tabla

| Documento | Qué contiene |
|---|---|
| Política | "Principios, alcance, obligación de reportar, autoridad y apoyo de Dirección." |
| Plan de respuesta | "Quién activa, coordina, escala, comunica y recupera en cualquier incidente." |
| Playbook | "Decisiones y acciones para un escenario específico: ransomware, BEC, fuga, nube." |
| Runbook | "Secuencia técnica detallada, manual o automatizada, con entradas, validaciones y rollback." |

## Criterio de decisión

Lo que distingue a los cuatro es la generalidad y el nivel de decisión. La política y el plan valen para cualquier incidente; el playbook vale para un escenario y el runbook para una secuencia técnica. Un playbook "convierte un escenario en decisiones ejecutables", y de un runbook la fuente pide que "Automatice solo lo verificable y reversible".

## Cuándo elegir cada uno

- Política: para fijar autoridad y la obligación de reportar.
- Plan: para definir quién activa y escala en cualquier incidente.
- Playbook: para un escenario priorizado, como ransomware o BEC.
- Runbook: para automatizar o detallar un paso técnico concreto.

## Relacionado

[[practicas/playbooks-ransomware-y-bec]] · [[practicas/construccion-del-plan-de-respuesta]] · [[frameworks/iso-27035-y-mapeo-de-marcos]]

## Procedencia

- **Tabla** — incidentes-clase p.13
- **Criterio de decisión** — incidentes-clase p.41 · p.46 · incluye comentario del sistema
- **Cuándo elegir cada uno** — sin cita: comentario del sistema
