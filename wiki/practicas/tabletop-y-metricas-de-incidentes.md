---
id: aspectos-de-seguridad-informatica/practicas/tabletop-y-metricas-de-incidentes
tipo: practica
tema: gestion-de-incidentes
fuentes: [incidentes-clase p.47, incidentes-clase p.48, incidentes-clase p.49]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Tabletop y métricas de gestión de incidentes

La confianza en un plan se gana ensayándolo y midiéndolo. El tabletop prueba decisiones, y las métricas dicen si la respuesta mejora o solo acumula cierres.

## Qué es

El tabletop presenta "injects" sucesivos sobre un escenario, por ejemplo ransomware en un servicio crítico, y el grupo decide declaración, contención y comunicación en cada uno. "El tabletop se evalúa por calidad de decisiones, no por adivinar": se mira Control, Equilibrio y Confianza. Las métricas se agrupan en velocidad (MTTD, tiempo a declarar, contener y recuperar), calidad, preparación y mejora.

## Cuándo aplica

Para validar decisiones, roles y comunicación de un plan, y para cerrar la hoja de ruta de 90 días con "Tabletop, correcciones, métricas, playbooks restantes y calendario de mantenimiento".

## Cuándo NO aplica

El tabletop no prueba restauraciones ni herramientas: eso requiere simulación técnica. Es parte de la escalera "Revisión guiada, tabletop, simulación técnica y prueba integrada".

## Antipatrón

Medir mal. La fuente advierte "No premiar cierres apresurados", "Cobertura no equivale a eficacia" y "Cerrar solo con evidencia de eficacia".

## Relacionado

[[practicas/construccion-del-plan-de-respuesta]] · [[practicas/playbooks-ransomware-y-bec]] · [[frameworks/roles-e-incident-command]]

## Procedencia

- **Qué es** — incidentes-clase p.47 · p.48 · p.49
- **Cuándo aplica** — incidentes-clase p.50 · incluye comentario del sistema
- **Cuándo NO aplica** — incidentes-clase p.38 · incluye comentario del sistema
- **Antipatrón** — incidentes-clase p.49
