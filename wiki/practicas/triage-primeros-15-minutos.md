---
id: aspectos-de-seguridad-informatica/practicas/triage-primeros-15-minutos
tipo: practica
tema: gestion-de-incidentes
fuentes: [incidentes-clase p.14, incidentes-clase p.15]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Triage en los primeros 15 minutos

Cuando suena una alerta, los primeros minutos deciden si el incidente tiene dueño o se pierde. El triage ordena esos minutos alrededor de cinco preguntas, y obliga a declarar antes de tener todo claro.

## Qué es

"Los primeros 15 minutos deben producir cinco respuestas": "¿Es real?" (validar señal, fuente, hora, usuario, activo y comportamiento), "¿Qué afecta?", "¿Sigue activo?", "¿Qué urgencia?" y "¿Quién lidera?". Se reparten en cinco tramos de tres minutos. El resultado mínimo es: "incidente registrado, dueño asignado, severidad inicial y próxima actualización acordada."

## Cuándo aplica

Ante cualquier alerta que pueda ser un incidente. La detección depende "tanto de contexto como de tecnología", y exige una "Capacidad mínima": hora sincronizada, retención de logs, acceso de emergencia, inventario y canal de reporte alternativo.

## Cuándo NO aplica

No reemplaza la investigación: el triage solo decide si hay incidente, cómo clasificarlo y quién lo lidera. El análisis profundo y la erradicación son etapas posteriores.

## Antipatrón

Esperar certeza para declarar. La fuente lo contradice: "Declarar temprano evita que una alerta grave quede sin dueño".

## Relacionado

[[definiciones/evento-incidente-crisis]] · [[modelos/severidad-de-incidentes]] · [[frameworks/roles-e-incident-command]]

## Procedencia

- **Qué es** — incidentes-clase p.15
- **Cuándo aplica** — incidentes-clase p.14
- **Cuándo NO aplica** — sin cita: comentario del sistema
- **Antipatrón** — incidentes-clase p.18
