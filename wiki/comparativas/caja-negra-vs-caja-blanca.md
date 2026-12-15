---
id: aspectos-de-seguridad-informatica/comparativas/caja-negra-vs-caja-blanca
tipo: comparativa
tema: hacking-y-pentesting
fuentes: [hacking-pentest-clase p.43]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Caja negra vs caja blanca

La cantidad de información que recibe el testeador define qué tan realista y qué tan eficiente es la prueba. Es una de las primeras decisiones al planificar un pentest.

## Tabla

| Enfoque | Información entregada | Ventajas | Desventajas |
|---|---|---|---|
| Caja negra | "No se le entrega información al testeador, salvo la dirección IP o la URL" | "Imita el punto de vista de los atacantes malintencionados" | "Consume tiempo y recursos" |
| Caja blanca | "Se provee información detallada de los sistemas y de la arquitectura" | "Permite al testeador pasar rápidamente a trabajos de valor agregado" | "No puede descubrir datos filtrados al espacio público que se habrían encontrado durante la fase de reconocimiento" |

## Criterio de decisión

Lo que decide es el objetivo: realismo del atacante o eficiencia del tiempo disponible. Si el tiempo es limitado, caja blanca rinde más; si se quiere medir lo que vería un atacante externo, caja negra.

## Cuándo elegir cada uno

- Caja negra: para imitar a un atacante sin conocimiento previo, y se dispone de tiempo.
- Caja blanca: para llegar rápido a hallazgos de valor y se acepta perder el reconocimiento externo.

## Relacionado

[[definiciones/ethical-hacking-y-pentesting]] · [[modelos/fases-de-un-pentest]]

## Procedencia

- **Tabla** — hacking-pentest-clase p.43
- **Criterio de decisión** — hacking-pentest-clase p.43 · incluye comentario del sistema
- **Cuándo elegir cada uno** — sin cita: comentario del sistema
