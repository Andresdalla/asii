---
id: aspectos-de-seguridad-informatica/practicas/modelado-de-amenazas
tipo: practica
tema: desarrollo-seguro
fuentes: [devsecops-clase p.24, devsecops-clase p.25, devsecops-clase p.27, devsecops-clase p.28, devsecops-clase p.29, devsecops-clase p.30, devsecops-clase p.32, devsecops-clase p.33, devsecops-clase p.55, devsecops-clase p.56, devsecops-clase p.60, devsecops-clase p.61]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelado de amenazas

El modelado de amenazas es un análisis de riesgo técnico del diseño, hecho antes de construir. Convierte el diseño en una conversación estructurada sobre riesgo.

## Qué es

"Un proceso continuo de análisis y evaluación de riesgos del software" que busca identificar riesgos técnicos, comprender cómo se materializarían los ataques y decidir qué priorizar y qué aceptar. La clase lo trata como sinónimo de análisis de riesgos. Son cinco pasos: composición del equipo, descomposición, amenazas (con STRIDE y árboles de ataque), priorización (con impacto, probabilidad o DREAD) y mitigación. Un equipo efectivo tiene facilitador, arquitecto, desarrolladores, QA, operaciones y negocio. El método completo: DFD, STRIDE, árboles, DREAD, priorizar y mitigar.

## Cuándo aplica

Cuando se diseña o cambia algo. "No es una actividad única: se revisa cuando cambia el diseño, el contexto, los datos, la exposición o el negocio." Se considera terminado cuando las amenazas significativas están identificadas, cada una priorizada tiene al menos una mitigación y cada acción tiene responsable, estado y evidencia.

## Cuándo NO aplica

No sustituye las pruebas de la aplicación ya construida: las amenazas se transforman en escenarios de prueba. Y "No sobrecargar: demasiada gente puede diluir el foco".

## Antipatrón

El diseño ad-hoc con "Seguridad reactiva": se revisa al final "cuando cambiar arquitectura es más caro y lento". La frase de cierre: "No podemos proteger lo que no entendemos, y no podemos priorizar lo que no modelamos".

## Relacionado

[[modelos/dfd-diagrama-de-flujo-de-datos]] · [[definiciones/stride]] · [[definiciones/dread-y-priorizacion-de-amenazas]]

## Procedencia

- **Qué es** — devsecops-clase p.27 · p.28 · p.29 · p.33 · p.56
- **Cuándo aplica** — devsecops-clase p.29 · p.55
- **Cuándo NO aplica** — devsecops-clase p.30 · p.32
- **Antipatrón** — devsecops-clase p.24 · p.61
