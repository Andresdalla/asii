---
id: aspectos-de-seguridad-informatica/practicas/security-gates-evidencias-y-metricas
tipo: practica
tema: desarrollo-seguro
fuentes: [devsecops-clase p.17, devsecops-clase p.18, devsecops-clase p.19]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Security gates, evidencias y métricas

Un pipeline seguro decide qué se libera y deja pruebas de por qué. La práctica define gates que bloquean lo grave, evidencias que lo respaldan y métricas que muestran la tendencia.

## Qué es

Security gates: "Bloquear críticos explotables", "Exigir remediación o excepción formal" y "Validar criterios antes de producción". Evidencias: reportes SAST/SCA/DAST, threat model aprobado, pull request y code review, aprobación de cambio y plan de remediación. Métricas: "% apps escaneadas", "MTTR de vulnerabilidades", "Críticos abiertos por release", "Excepciones activas" y "Cobertura de MFA y secretos".

## Cuándo aplica

En cada release. El ejercicio de la clase pide una matriz con "etapa SDLC, riesgo, control, herramienta, evidencia y criterio de aceptación" para una aplicación web de pagos con login, panel administrativo, API, integración con tarjetas y despliegue cloud.

## Cuándo NO aplica

Un gate que bloquea todo no sirve: "No bloquear todo: priorizar por riesgo". Las excepciones existen, pero deben ser formales.

## Antipatrón

Medir cantidad de escaneos sin mirar qué se corrige, o cerrar vulnerabilidades sin evidencia. Es el mismo error que [[practicas/aseguramiento-y-madurez]] señala con "Controles sin dueño ni evidencia".

## Relacionado

[[comparativas/herramientas-de-seguridad-por-etapa]] · [[modelos/de-devops-a-devsecops]] · [[comparativas/kpi-kri-kci]]

## Procedencia

- **Qué es** — devsecops-clase p.17
- **Cuándo aplica** — devsecops-clase p.18 · p.19
- **Cuándo NO aplica** — devsecops-clase p.17
- **Antipatrón** — devsecops-clase p.17 · incluye comentario del sistema
