---
id: aspectos-de-seguridad-informatica/practicas/linea-base-de-controles-operativos
tipo: practica
tema: gobierno-y-gestion-de-riesgo
fuentes: [gobierno-riesgo-clase p.52, gobierno-riesgo-clase p.54, gobierno-riesgo-clase p.55, gobierno-riesgo-clase p.56, gobierno-riesgo-clase p.57, gobierno-riesgo-clase p.61]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Línea base de controles operativos

La operación de seguridad reparte controles entre reducir exposición, descubrir temprano y limitar impacto. Identidad y datos funcionan como planos transversales, y proveedores y desarrollo extienden el perímetro.

## Qué es

"El portafolio debe prevenir, detectar, responder y recuperar": "Reducir exposición" (inventario, configuración segura, mínimo privilegio, segmentación, parches y desarrollo seguro), "Descubrir temprano" (logs, monitoreo, alertas, inteligencia) y "Limitar impacto" (respuesta, aislamiento, respaldos, alternativas). Identidad y datos son "planos de control transversales", y las decisiones se apoyan en contexto: usuario, dispositivo, ubicación, sensibilidad y comportamiento.

## Cuándo aplica

En toda organización, empezando por la línea base IG1. Los respaldos se tratan como cadena con vulnerabilidades, configuración y logs: "Copias aisladas, integridad, pruebas, prioridad por BIA y credenciales separadas". La respuesta atraviesa las seis funciones: Preparar, Detectar, Responder, Recuperar y Aprender.

## Cuándo NO aplica

Los controles no bastan sin la extensión al perímetro: proveedores ("Debida diligencia por riesgo", "derecho de auditoría", "estrategia de salida") y desarrollo ("SAST, SCA, DAST y secretos").

## Antipatrón

Restaurar sin validar: "Restaurar rápido no sirve si se restaura desde activos comprometidos o sin validar integridad." Y "Proveedores evaluados solo al contratar".

## Relacionado

[[frameworks/cis-controls-v8-1]] · [[practicas/backups-que-se-pueden-restaurar]] · [[frameworks/nist-800-61r3-y-csf]]

## Procedencia

- **Qué es** — gobierno-riesgo-clase p.52 · p.54
- **Cuándo aplica** — gobierno-riesgo-clase p.55 · p.57
- **Cuándo NO aplica** — gobierno-riesgo-clase p.56
- **Antipatrón** — gobierno-riesgo-clase p.61 · p.68
