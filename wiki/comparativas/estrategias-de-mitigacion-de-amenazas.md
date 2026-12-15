---
id: aspectos-de-seguridad-informatica/comparativas/estrategias-de-mitigacion-de-amenazas
tipo: comparativa
tema: desarrollo-seguro
fuentes: [devsecops-clase p.53, devsecops-clase p.54]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Estrategias de mitigación de amenazas: asumir, alertar, eliminar y corregir

No toda amenaza se resuelve igual. La clase propone cuatro estrategias y exige que cada decisión quede vinculada a una evidencia.

## Tabla

| Estrategia | Cuándo | Ejemplo de la fuente |
|---|---|---|
| Asumir riesgo | "puede ser temporal o excepcional. Debe quedar documentado y aprobado." | Riesgo residual aceptado con "Aprobación formal y fecha de revisión" |
| Alertar al usuario | Riesgo bajo o necesidad de negocio | "Advertencia clara antes de habilitar función" |
| Eliminar | "si el costo o el riesgo supera el beneficio esperado" | "Retirar exportación masiva hasta rediseño" |
| Corregir | Controles técnicos o cambios arquitectónicos | BOLA: "Autorización por objeto en backend + pruebas negativas" |

## Criterio de decisión

"La decisión debe vincularse al riesgo, al negocio, al costo, al plazo y al apetito de riesgo." Corregir "suele ser costoso, pero es la opción que más reduce riesgo cuando la amenaza es relevante". Y hay que "Evitar que 'no hacer nada' sea la opción por defecto".

## Cuándo elegir cada uno

- Asumir: cuando el residual es bajo y hay aprobación formal del dueño del riesgo.
- Alertar: si se alerta, el mensaje debe ser comprensible y la función debería estar desactivada por defecto.
- Eliminar: cuando la función es riesgosa y no esencial.
- Corregir: cuando la amenaza es relevante.

## Relacionado

[[practicas/tratamiento-y-aceptacion-del-riesgo]] · [[definiciones/dread-y-priorizacion-de-amenazas]] · [[practicas/modelado-de-amenazas]]

## Procedencia

- **Tabla** — devsecops-clase p.53 · p.54
- **Criterio de decisión** — devsecops-clase p.53
- **Cuándo elegir cada uno** — devsecops-clase p.53
