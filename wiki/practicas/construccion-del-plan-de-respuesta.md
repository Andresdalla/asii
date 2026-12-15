---
id: aspectos-de-seguridad-informatica/practicas/construccion-del-plan-de-respuesta
tipo: practica
tema: gestion-de-incidentes
fuentes: [incidentes-clase p.30, incidentes-clase p.31, incidentes-clase p.32, incidentes-clase p.33, incidentes-clase p.34, incidentes-clase p.35, incidentes-clase p.36, incidentes-clase p.37, incidentes-clase p.38, incidentes-clase p.40]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Construcción del plan de respuesta en ocho decisiones

Un plan de respuesta no se escribe como un documento sino como una secuencia de decisiones tomadas antes de que haya presión. La clase las ordena en ocho, desde el mandato hasta el mantenimiento.

## Qué es

"Un buen plan se construye en ocho decisiones": Mandato, Riesgo, Equipo, Activación, Operación, Comunicación, Recuperación y Mejora. El mandato "debe autorizar antes de que exista presión", con autoridad para declarar, aislar, adquirir evidencia y convocar recursos. Se empieza "por servicios y escenarios, no por herramientas". El equipo debe estar "listo para ausencias y fuera de horario", con titular y suplente por rol.

## Cuándo aplica

Siempre que la organización no tenga un plan o el que tiene no se pueda activar. El flujo de trabajo debe sobrevivir a la caída de plataformas: "Registrar → validar → declarar → contener → investigar → erradicar → recuperar → cerrar → mejorar." Recuperar exige "Causa o vector controlado", "Backups verificados y restauración probada" y "Riesgo residual aceptado".

## Cuándo NO aplica

El plan no sustituye a los playbooks de escenario: define quién activa y coordina "en cualquier incidente", y el detalle por tipo vive en [[comparativas/politica-plan-playbook-y-runbook]].

## Antipatrón

El plan que depende del correo o del SSO. La prueba de calidad: "¿Sobrevive a la caída de correo/SSO?", respondida con "Copias offline, canal alternativo y accesos de emergencia probados". Y el plan que solo se archiva: "Un plan está listo cuando se puede usar, probar y auditar".

## Relacionado

[[frameworks/roles-e-incident-command]] · [[practicas/tabletop-y-metricas-de-incidentes]] · [[practicas/playbooks-ransomware-y-bec]]

## Procedencia

- **Qué es** — incidentes-clase p.30 · p.31 · p.32 · p.33
- **Cuándo aplica** — incidentes-clase p.35 · p.37
- **Cuándo NO aplica** — incidentes-clase p.13 · incluye comentario del sistema
- **Antipatrón** — incidentes-clase p.40
