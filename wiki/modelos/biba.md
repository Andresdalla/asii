---
id: aspectos-de-seguridad-informatica/modelos/biba
tipo: modelo
tema: control-de-acceso
fuentes: [accesos-fs3 p.46, accesos-fs3 p.47, accesos-fs3 p.48, accesos-fs3 p.49, accesos-fs3 p.56, accesos-fs3 p.57, accesos-fs3 p.58, accesos-fs3 p.60, accesos-fs3 p.62, accesos-fs3 p.63, accesos-fs3 p.69, accesos-fs3 p.70]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo de integridad de Biba

Biba lleva a la integridad la idea de BLP: así como BLP evita que la información secreta fluya hacia abajo, Biba evita que la información mala fluya hacia arriba. Importa porque en el mundo comercial la integridad suele pesar más que la confidencialidad.

## Qué modela

La integridad "se relaciona con cuánto se confía en una entidad para producir, proteger o modificar los datos". La etiqueta de integridad de un objeto indica su confiabilidad y la de un sujeto "mide el nivel de 'confianza' que uno pone en su capacidad de producir / manejar la información". La metapolítica: "No permita que la mala información 'manche' la buena información." Ken Biba (1977) propuso tres políticas, y "Solo la política de Integridad Estricta tuvo una gran influencia permanente".

## Axiomas

La Integridad Estricta es "la 'dual' de BLP". Propiedad de Integridad Simple: el sujeto s puede leer el objeto o solo si "i(s) ≤ i(o)". Propiedad * de Integridad: puede escribir solo si "i(o) ≤ i(s)". Así "un sujeto solo puede leer objetos en su propio nivel de integridad o superior", y "solo puede escribir objetos en su propio nivel de integridad o inferior". Su objetivo es evitar "que la información fluya hacia arriba desde niveles inferiores en Integridad".

## Limitaciones

Las etiquetas de integridad "no son etiquetas de autorización": Confidencialidad e Integridad "son ortogonales" y se aplican por separado o en conjunto, caso en que "Se permite el acceso solo si lo permiten las reglas BLP y las reglas de Biba". Además, un programa "puede dañar la integridad sin interacción con el mundo externo".

## Críticas

La Integridad Estricta "pone muy poca confianza en los sujetos y restringe todas las lecturas y escrituras". Las otras dos políticas relajan esa desconfianza: ver [[comparativas/politicas-de-integridad-de-biba]].

## Relacionado

[[modelos/bell-lapadula]] · [[comparativas/politicas-de-integridad-de-biba]] · [[modelos/lipner-matriz-de-integridad]]

## Procedencia

- **Qué modela** — accesos-fs3 p.47 · p.48 · p.56 · p.60 · p.61
- **Axiomas** — accesos-fs3 p.62 · p.63 · p.70
- **Limitaciones** — accesos-fs3 p.47 · p.53 · p.69 · p.70
- **Críticas** — accesos-fs3 p.60
