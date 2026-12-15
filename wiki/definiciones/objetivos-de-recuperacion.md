---
id: aspectos-de-seguridad-informatica/definiciones/objetivos-de-recuperacion
tipo: definicion
tema: continuidad-del-negocio
fuentes: [bcp-drp-clase p.13, bcp-drp-clase p.28]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Definición de MTPD, RTO, RPO y WRT

Cuatro siglas miden cuatro cosas distintas, y mezclarlas es el error más común al diseñar continuidad. Cada una responde una pregunta sobre un reloj propio: cuánto aguanta el negocio, cuánto tarda en volver el servicio, cuántos datos se pueden perder y cuánto falta después de que TI termina.

## Enunciado

La presentación define los cuatro objetivos por la pregunta que responde cada uno. MTPD o MAO: "¿Cuándo el impacto se vuelve inaceptable?". RTO: "¿En cuánto tiempo debe restablecerse el servicio?". RPO: "¿Cuánta pérdida temporal de datos es tolerable?". WRT: "¿Cuánto tiempo necesita el negocio después de TI?". La primera es el techo del negocio; las otras tres se ubican por debajo de ese techo.

Los dos primeros relojes expresan necesidad, no capacidad: "RTO y RPO expresan necesidad; la arquitectura debe demostrar que puede cumplirlos."

## Ejemplo

La propia fuente los baja a un servicio: "Facturación: 24 h" para el MTPD, "ERP disponible: 8 h" para el RTO, "Transacciones: 15 min" para el RPO y "Validación y backlog: 2 h" para el WRT. Se lee así: si facturación se cae, a las 24 horas el daño ya es inaceptable; el ERP tiene que volver en 8; no se toleran más de 15 minutos de transacciones perdidas; y el negocio necesita 2 horas extra para validar y ponerse al día una vez que TI entrega el sistema.

## Contraejemplo

Un RTO de 8 horas que solo cuenta el tiempo técnico de restauración no se cumple. La fuente da la regla de la brecha: "Si la suma de decisión + preparación + restauración + validación supera el RTO, existe una brecha." Un DRP que restaura en 6 horas pero tarda 3 en decidir y 2 en validar entrega el servicio a las 11 horas, y el RTO de 8 está incumplido aunque el backup haya funcionado.

## Confusiones frecuentes

El RTO y el RPO se confunden porque los dos se expresan en tiempo, pero uno mide cuánto dura la interrupción y el otro cuántos datos se pierden hacia atrás. El WRT se olvida porque ocurre después de TI, y sin él el servicio figura como recuperado cuando el negocio todavía no puede operar. Cómo se fijan estos valores se explica en [[definiciones/bia]].

## Relacionado

[[definiciones/bia]] · [[modelos/secuencia-de-recuperacion-drp]] · [[comparativas/arquitecturas-de-recuperacion]]

## Procedencia

- **Enunciado** — bcp-drp-clase p.13 · p.10 · incluye comentario del sistema
- **Ejemplo** — bcp-drp-clase p.13 · incluye comentario del sistema
- **Contraejemplo** — bcp-drp-clase p.28 · incluye comentario del sistema
- **Confusiones frecuentes** — sin cita: comentario del sistema
