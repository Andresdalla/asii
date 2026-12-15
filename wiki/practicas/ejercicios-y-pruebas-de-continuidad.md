---
id: aspectos-de-seguridad-informatica/practicas/ejercicios-y-pruebas-de-continuidad
tipo: practica
tema: continuidad-del-negocio
fuentes: [bcp-drp-clase p.37, bcp-drp-clase p.41, bcp-drp-clase p.42, bcp-drp-clase p.43, bcp-drp-clase p.50]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Ejercicios y pruebas de continuidad

Un plan que nunca se probó es una hipótesis. Esta práctica sube la confianza con ejercicios cada vez más reales y cierra con un debrief que convierte decisiones en mejoras medibles.

## Qué es

"La confianza crece con una escalera de ejercicios" de cuatro peldaños: Revisión ("Walkthrough de roles, contactos y procedimientos."), Tabletop ("Decisiones, información, coordinación y comunicación."), Prueba técnica ("Backup, failover, restauración, red e integraciones.") y Simulación ("BCP + DRP + crisis + terceros con operación real controlada."). El debrief organiza lo que funcionó, la brecha y la acción con dueño, fecha, prioridad y evidencia.

## Cuándo aplica

En todo servicio con BIA vigente. La métrica que lo justifica es "Mida capacidad demostrada, no volumen de documentos", con indicadores como "RTO/RPO probado vs. objetivo". El guion mínimo pide objetivo, alcance, criterio de éxito, seguridad, ejecución y mejora.

## Cuándo NO aplica

El tabletop no prueba tecnología: "No se evalúa adivinar la causa: se evalúa coordinar decisiones defendibles." Para validar un backup o un failover hace falta la prueba técnica, no la mesa de discusión.

## Antipatrón

Cerrar por documentación. Entre las señales de alerta de la fuente figuran "Cobertura sin evidencia", "Promesas no ensayadas", "Medir solo tiempo técnico" y "Cerrar por documentación".

## Relacionado

[[practicas/backups-que-se-pueden-restaurar]] · [[frameworks/roles-activacion-y-raci]] · [[frameworks/iso-22301-y-marcos-de-continuidad]]

## Procedencia

- **Qué es** — bcp-drp-clase p.42 · p.41
- **Cuándo aplica** — bcp-drp-clase p.43 · p.50
- **Cuándo NO aplica** — bcp-drp-clase p.37 · incluye comentario del sistema
- **Antipatrón** — bcp-drp-clase p.43
