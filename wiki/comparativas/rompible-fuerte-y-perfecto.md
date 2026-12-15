---
id: aspectos-de-seguridad-informatica/comparativas/rompible-fuerte-y-perfecto
tipo: comparativa
tema: criptografia
fuentes: [cripto-fs4 p.19, cripto-fs4 p.20, cripto-fs4 p.35, cripto-fs4 p.36, cripto-fs4 p.37]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Cifrado rompible, fuerte y perfecto

La fortaleza de un cifrado se mide en tres grados. Casi todos los algoritmos son rompibles; la pregunta útil es si hay un ataque mejor que probar todas las claves.

## Tabla

| Grado | Definición de la fuente |
|---|---|
| Rompible | "dado el tiempo suficiente y los datos (que no incluyen la clave), un analista puede recuperar el texto plano" |
| Fuerte | "no hay un enfoque analítico que sea sustancialmente más rápido que la fuerza bruta" |
| Perfecto | "no se redujera el espacio de búsqueda a partir del conocimiento previo" del algoritmo y del texto cifrado |

## Criterio de decisión

Ser rompible no alcanza para preocuparse: "Ser rompible no significa que sea factible de romperse", porque el analista tiene recursos limitados. Para los fuertes, "Cuanto mayor sea el espacio de claves, más tiempo se requiere para encontrar la clave por búsqueda". El cifrado perfecto exige, según Shannon, "tantas claves posibles como textos planos, con la clave elegida al azar", como en [[modelos/one-time-pad]].

## Cuándo elegir cada uno

En la práctica se usa un cifrado fuerte, no perfecto: "La mayoría de los algoritmos fuertes son aún rompibles". El perfecto existe en teoría pero tiene el problema de la distribución de claves.

## Relacionado

[[modelos/one-time-pad]] · [[modelos/aes]] · [[practicas/no-inventar-criptografia]]

## Procedencia

- **Tabla** — cripto-fs4 p.19 · p.20 · p.35
- **Criterio de decisión** — cripto-fs4 p.19 · p.20 · p.37
- **Cuándo elegir cada uno** — cripto-fs4 p.20 · p.40 · incluye comentario del sistema
