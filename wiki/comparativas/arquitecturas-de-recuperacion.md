---
id: aspectos-de-seguridad-informatica/comparativas/arquitecturas-de-recuperacion
tipo: comparativa
tema: continuidad-del-negocio
fuentes: [bcp-drp-clase p.21, bcp-drp-clase p.27]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Backup, standby y activo-activo

Las arquitecturas de recuperación tecnológica no son mejores o peores: compran tiempo a distinto costo. Elegir una es traducir el RTO y el RPO del BIA en dinero y complejidad.

## Tabla

| Patrón | Tiempo esperado | Fortaleza | Riesgo o costo |
|---|---|---|---|
| Backup + reconstrucción | Horas–días | Costo menor; flexibilidad | RTO largo y mayor dependencia operativa |
| Cold / warm standby | Horas | Capacidad reservada | Configuración, datos y pruebas pueden divergir |
| Hot standby | Minutos | Recuperación rápida | Costo y complejidad de consistencia |
| Activo–activo | Segundos–minutos | Continuidad y escalabilidad | Falla común, diseño y operación complejos |

## Criterio de decisión

Manda el objetivo de recuperación, no el costo ni la elegancia. La fuente lo plantea como ejercicio con un servicio de pedidos con "MTPD: 24 h", "RTO: 6 h" y "RPO: 30 min", y pide defender si la opción elegida "¿Cumple RTO y RPO completos?", qué "falla común" queda y qué prueba exigirían. Un backup diario no cumple un RPO de 30 minutos por construcción.

## Cuándo elegir cada uno

- Backup + reconstrucción: cuando el servicio tolera horas o días de caída y el presupuesto es el límite.
- Warm standby: cuando se necesita volver en horas y se acepta mantener el alterno sincronizado.
- Hot standby: cuando el RTO se mide en minutos.
- Activo–activo: cuando no se tolera corte, y se puede pagar la complejidad y el riesgo de falla común.

## Relacionado

[[definiciones/objetivos-de-recuperacion]] · [[modelos/secuencia-de-recuperacion-drp]] · [[practicas/backups-que-se-pueden-restaurar]]

## Procedencia

- **Tabla** — bcp-drp-clase p.21
- **Criterio de decisión** — bcp-drp-clase p.27 · incluye comentario del sistema
- **Cuándo elegir cada uno** — sin cita: comentario del sistema
