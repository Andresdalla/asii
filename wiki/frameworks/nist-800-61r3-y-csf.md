---
id: aspectos-de-seguridad-informatica/frameworks/nist-800-61r3-y-csf
tipo: framework
tema: gestion-de-incidentes
fuentes: [incidentes-clase p.8, incidentes-clase p.9]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Framework NIST SP 800-61 Rev. 3 y CSF 2.0

La revisión 3 de NIST cambia el lugar de la respuesta a incidentes: deja de ser un ciclo del SOC y pasa a ser una capacidad transversal de la organización. Es el marco de referencia más actual de la clase y estructura todo lo demás.

## Roles

El marco no define personas sino funciones. Las seis de CSF 2.0 reparten el trabajo así: GOVERN ("Mandato, riesgo, autoridad, terceros y supervisión."), IDENTIFY ("Activos, servicios, dependencias, impacto y riesgos."), PROTECT ("Controles, resiliencia, backups, accesos y capacitación."), DETECT ("Monitoreo, análisis, correlación y declaración."), RESPOND ("Contener, coordinar, comunicar, analizar y mitigar.") y RECOVER ("Restaurar, validar, monitorear y comunicar recuperación.").

## Artefactos

El modelo anterior era un ciclo operativo: "Preparación Detección y análisis Contención, erradicación y recuperación Actividad posterior". La fuente dice que "Sigue siendo útil para ejecutar, pero no alcanza como modelo de gobierno." El nuevo agrega MEJORA, que recibe "lecciones en todo momento".

## Ceremonias

Las funciones se agrupan por momento: "Govern, Identify y Protect preparan. Detect, Respond y Recover operan. Improvement recibe lecciones en todo momento."

## Críticas

Adoptar solo el ciclo viejo deja la respuesta aislada: "La respuesta deja de ser un proceso aislado del SOC." Sin gobierno ni preparación, la parte operativa no tiene mandato ni recursos.

## Relacionado

[[frameworks/iso-27035-y-mapeo-de-marcos]] · [[definiciones/evento-incidente-crisis]] · [[practicas/construccion-del-plan-de-respuesta]]

## Procedencia

- **Roles** — incidentes-clase p.9
- **Artefactos** — incidentes-clase p.8
- **Ceremonias** — incidentes-clase p.8
- **Críticas** — incidentes-clase p.8 · incluye comentario del sistema
