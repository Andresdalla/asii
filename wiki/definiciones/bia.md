---
id: aspectos-de-seguridad-informatica/definiciones/bia
tipo: definicion
tema: continuidad-del-negocio
fuentes: [bcp-drp-clase p.12, bcp-drp-clase p.14, bcp-drp-clase p.17, bcp-drp-clase p.47]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Definición de BIA

El BIA (Business Impact Analysis) es el punto de partida de toda la continuidad: sin él, las prioridades salen de la intuición o del inventario de servidores. Define qué se protege primero, cuánto tiempo se puede estar caído y de qué depende cada servicio.

## Enunciado

La fuente no da una definición formal de una línea, sino su función: "Convierte impacto creciente en prioridades, dependencias y objetivos de recuperación." Y la guía que lo respalda: "Guía para BIA; convierte impactos en prioridades y requisitos." El BIA mide el impacto por franjas, de "0–2 h" a "24–72 h", y el daño pasa por cuatro grados: "Molestia", "Pérdida operativa", "Incumplimiento" y "Daño severo".

## Ejemplo

Con el impacto por franjas se arma la priorización. La fuente la ordena en niveles, por ejemplo "Tier 0" para "Seguridad, vida, obligación inmediata" con objetivo de "Minutos–2 h", hasta "Tier 3" para lo "Diferible sin impacto severo" con más de 24 h. El resultado se vuelca en una ficha por servicio con campos como "Servicio / resultado", "Impacto en el tiempo", "Tolerancia y objetivos", "Dependencias", "Alternativas" y "Brecha".

## Contraejemplo

Un BIA hecho con una encuesta no vale: "RTO y RPO no deben salir de una encuesta aislada". Los objetivos tienen que cruzar la "Necesidad del negocio" con la "Capacidad demostrada". Otro modo de falla es el mapa incompleto: "Una dependencia oculta puede invalidar toda prioridad", porque el objetivo del servicio queda limitado por su dependencia más lenta y menos sustituible.

## Confusiones frecuentes

Un BIA no es un plan: define la necesidad, y el plan viene después de elegir la estrategia. Tampoco es un inventario de sistemas. El principio de la fuente es "Servicio antes que sistema": la prioridad nace del resultado empresarial y sus dependencias.

## Relacionado

[[definiciones/objetivos-de-recuperacion]] · [[comparativas/bcp-drp-incidentes-y-crisis]] · [[practicas/ejercicios-y-pruebas-de-continuidad]]

## Procedencia

- **Enunciado** — bcp-drp-clase p.11 · p.7 · p.12
- **Ejemplo** — bcp-drp-clase p.17 · p.47 · incluye comentario del sistema
- **Contraejemplo** — bcp-drp-clase p.14 · p.15
- **Confusiones frecuentes** — bcp-drp-clase p.10 · incluye comentario del sistema
