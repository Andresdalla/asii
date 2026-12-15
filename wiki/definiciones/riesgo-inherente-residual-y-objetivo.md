---
id: aspectos-de-seguridad-informatica/definiciones/riesgo-inherente-residual-y-objetivo
tipo: definicion
tema: gobierno-y-gestion-de-riesgo
fuentes: [gobierno-riesgo-clase p.23, gobierno-riesgo-clase p.31, gobierno-riesgo-clase p.74]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Definición de riesgo, escenario y niveles de riesgo

La clase define el riesgo como un escenario, no como una etiqueta, y distingue tres niveles: inherente, residual actual y residual objetivo. Esa separación es lo que permite saber cuánto reduce realmente un control.

## Enunciado

El riesgo es "Incertidumbre que afecta objetivos", que "Puede generar pérdida u oportunidad". Un escenario útil tiene cuatro partes: "Una fuente de amenaza", que "Explota una condición o vulnerabilidad", "Afecta un activo o servicio" y "Produce una consecuencia empresarial". Los niveles: Inherente, "Exposición antes de considerar controles relevantes"; Residual actual, "Exposición luego de controles existentes y su eficacia real, no la esperada"; y Residual objetivo, "Nivel esperado después del tratamiento. Debe quedar dentro de tolerancia."

## Ejemplo

La fuente evalúa "Ransomware en proveedor impide acceder al portal": probabilidad "Posible (3/5)", impacto "Mayor (4/5)", "Nivel 12/25 · requiere tratamiento". En el registro, el riesgo del proveedor SaaS baja de 16/25 inherente a 12/25 residual con las medidas actuales, y el plan apunta a bajarlo con una prueba semestral y un RTO de 4 h.

## Contraejemplo

"Riesgo alto" sin más no es un escenario: no dice fuente de amenaza, condición, activo ni consecuencia. La fuente lo marca como falla: "Riesgos escritos como etiquetas".

## Confusiones frecuentes

Residual no es lo mismo que aceptado: el residual "Puede exceder tolerancia o no haber sido aprobado". El glosario define riesgo residual como "Riesgo restante después de considerar controles". Ver [[practicas/tratamiento-y-aceptacion-del-riesgo]].

## Relacionado

[[definiciones/apetito-y-tolerancia]] · [[modelos/proceso-de-gestion-de-riesgo]]

## Procedencia

- **Enunciado** — gobierno-riesgo-clase p.23 · p.31
- **Ejemplo** — gobierno-riesgo-clase p.30 · p.36
- **Contraejemplo** — gobierno-riesgo-clase p.68
- **Confusiones frecuentes** — gobierno-riesgo-clase p.72 · p.74
