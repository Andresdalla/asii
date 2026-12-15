---
id: aspectos-de-seguridad-informatica/modelos/bell-lapadula
tipo: modelo
tema: control-de-acceso
fuentes: [accesos-fs3 p.32, accesos-fs3 p.33, accesos-fs3 p.34, accesos-fs3 p.35, accesos-fs3 p.36, accesos-fs3 p.38, accesos-fs3 p.39]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo Bell-LaPadula

Bell-LaPadula (BLP) es el modelo clásico de confidencialidad: formaliza la seguridad de múltiples niveles con dos reglas de lectura y escritura. A pesar de su antigüedad, "sigue siendo una piedra angular de la seguridad informática".

## Qué modela

David Bell y Leonard LaPadula (1973-75) formalizaron las relaciones anteriores. El modelo se compone de etiquetas de sensibilidad para los objetos, etiquetas de nivel de autorización para los sujetos, la relación dominante, la propiedad de seguridad simple (lectura), la propiedad * (escritura) y la propiedad de tranquilidad.

## Axiomas

Propiedad de Seguridad Simple: "Sujeto S con etiqueta de nivel de autorización de acceso (Ls, Cs) puede recibir acceso de Lectura al objeto O con etiqueta de sensibilidad (Lo, Co) solo si (Ls, Cs) ≥(Lo, Co)". Propiedad *: acceso de escritura "solo si (Ls, Cs) ≤ (Lo, Co)". En resumen, se asocian con "Leer hasta" y "Escribir desde": se lee hacia abajo y se escribe hacia arriba, para no filtrar información de un nivel alto a uno bajo. Tranquilidad fuerte: "los sujetos y los objetos no cambian las etiquetas durante la vida útil del sistema"; débil: no las cambian "si dicho cambio viola el 'espíritu' de la política de seguridad".

## Limitaciones

BLP solo cubre confidencialidad. Las preguntas que la clase deja sobre la tranquilidad: "¿Son demasiado restrictivas? ¿Qué pasa si un usuario necesita, para poder operar, diferentes niveles a lo largo del día?". Para integridad hace falta [[modelos/biba]].

## Críticas

Es una política obligatoria: "BLP es un sistema de control de acceso obligatorio, que se diferencia de un sistema discrecional" ([[comparativas/mac-vs-dac]]). La matriz de control de acceso asociada "sería enorme para la mayoría de los sistemas reales", por eso "está implícita en las reglas".

## Relacionado

[[definiciones/relacion-dominante]] · [[modelos/biba]] · [[comparativas/mac-vs-dac]]

## Procedencia

- **Qué modela** — accesos-fs3 p.38
- **Axiomas** — accesos-fs3 p.32 · p.33 · p.34 · p.35
- **Limitaciones** — accesos-fs3 p.35 · p.46
- **Críticas** — accesos-fs3 p.40 · p.43
