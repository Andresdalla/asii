---
id: aspectos-de-seguridad-informatica/frameworks/roles-e-incident-command
tipo: framework
tema: gestion-de-incidentes
fuentes: [incidentes-clase p.22, incidentes-clase p.23, incidentes-clase p.24, incidentes-clase p.25, incidentes-clase p.26]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Framework de roles, Incident Commander y autoridad

Una respuesta que funciona bajo presión necesita saber quién decide, quién ejecuta y quién registra. La clase lo organiza en tres niveles, un conductor único y una matriz de autoridad para las decisiones irreversibles.

## Roles

"Una respuesta madura opera en tres niveles conectados": Estratégico ("Dirección: riesgo, continuidad, prioridades, comunicación pública, autoridad y aceptación de impacto."), Táctico ("Incident Commander: objetivos, coordinación, decisiones, recursos, ritmo de actualización y escalamiento.") y Técnico ("CSIRT/SOC/TI: investigar, contener, preservar evidencia, remediar, restaurar y monitorear."). El núcleo incluye Incident Commander, Líder técnico, Scribe / cronología, Evidencia / forense y Dueño del servicio, cada uno con suplencia. Los roles ampliados, Legal · DPO · Compliance, BCM, Comunicaciones · RR. HH. y terceros, "se activan por criterios, no por intuición".

## Artefactos

La RACI cubre las decisiones irreversibles. Aislar red o servicio crítico la aprueba el "Dueño + autoridad designada"; notificar al regulador lo aprueba "Legal / DPO / Dirección"; negociar o considerar un pago, "Dirección autorizada". La fuente aclara: "Ejemplo; adaptar a gobierno, legislación y sector".

## Ceremonias

El Incident Commander "conduce el proceso, no cada herramienta". Sus tareas: declarar objetivos y prioridades, mantener panorama común, gestionar decisiones y bloqueos, fijar cadencia de actualizaciones, y escalar y cerrar formalmente.

## Críticas

Lo que el IC debe evitar es ejecutar todas las tareas técnicas, tomar decisiones legales sin asesoría, comunicar hipótesis como hechos, permitir varios canales paralelos, cerrar sin criterios de recuperación y depender de una sola persona. Los suplentes existen para esto último.

## Relacionado

[[practicas/comunicacion-y-evidencia-en-incidentes]] · [[modelos/severidad-de-incidentes]] · [[practicas/construccion-del-plan-de-respuesta]]

## Procedencia

- **Roles** — incidentes-clase p.22 · p.24 · p.25
- **Artefactos** — incidentes-clase p.26
- **Ceremonias** — incidentes-clase p.23
- **Críticas** — incidentes-clase p.23 · incluye comentario del sistema
