---
id: aspectos-de-seguridad-informatica/definiciones/evento-incidente-crisis
tipo: definicion
tema: gestion-de-incidentes
fuentes: [incidentes-clase p.5, incidentes-clase p.18]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Definición de evento, alerta, incidente y crisis

Respuesta a incidentes empieza por no confundir niveles. Un evento no es un incidente y un incidente no es una crisis, y de cada salto depende quién actúa, con qué autoridad y qué se comunica.

## Enunciado

La clase fija cuatro términos. Evento: "Ocurrencia observable: alerta, login, cambio o anomalía. Requiere contexto." Alerta: "Señal generada por una regla o herramienta. Puede ser verdadera o falsa." Incidente: "Evento confirmado que compromete o amenaza confidencialidad, integridad, disponibilidad o política." Crisis: "Impacto que supera la respuesta técnica y exige conducción ejecutiva, continuidad y comunicación pública." Entre incidente y crisis la fuente agrega el escalón "Incidente mayor": "Impacto o complejidad supera la respuesta ordinaria; activa gestión ampliada."

## Ejemplo

Una cuenta de finanzas inicia sesión desde otro país, se aprueba el MFA, se crea una regla de bandeja y un proveedor informa un cambio de cuenta bancaria. La debrief de la fuente lo declara "Incidente confirmado de identidad/BEC" con "Severidad S2": ya no es un evento aislado porque hay fraude potencial y datos expuestos.

## Contraejemplo

Un login desde otro país sin ninguna otra señal es un evento o una alerta que "Requiere contexto", no un incidente. Se vuelve incidente recién cuando se confirma que compromete o amenaza algún atributo de seguridad.

## Confusiones frecuentes

Alerta y evento se mezclan, pero la alerta es una señal de una herramienta que puede ser falsa. Incidente mayor y crisis también: el primero activa gestión ampliada técnica, la segunda lleva las decisiones a Dirección. Para qué nivel activar a quién ver [[modelos/severidad-de-incidentes]].

## Relacionado

[[modelos/severidad-de-incidentes]] · [[practicas/triage-primeros-15-minutos]] · [[frameworks/roles-e-incident-command]]

## Procedencia

- **Enunciado** — incidentes-clase p.5 · p.18
- **Ejemplo** — incidentes-clase p.19 · p.20 · incluye comentario del sistema
- **Contraejemplo** — incidentes-clase p.5 · incluye comentario del sistema
- **Confusiones frecuentes** — incidentes-clase p.18 · incluye comentario del sistema
