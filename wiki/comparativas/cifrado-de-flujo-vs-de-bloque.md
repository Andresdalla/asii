---
id: aspectos-de-seguridad-informatica/comparativas/cifrado-de-flujo-vs-de-bloque
tipo: comparativa
tema: criptografia
fuentes: [cripto-fs4 p.49, cripto-fs4 p.50, cripto-fs4 p.51, cripto-fs4 p.52, cripto-fs4 p.53]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Cifrado de flujo vs cifrado de bloque

Los algoritmos simétricos se dividen en los que cifran símbolo a símbolo y los que cifran grupos de símbolos. Cada diseño tiene ventajas y desventajas opuestas.

## Tabla

| Criterio | Flujo | Bloque |
|---|---|---|
| Qué cifra | "un símbolo de texto plano directamente en un símbolo del texto cifrado" | "un grupo de símbolos de texto plano como un bloque" |
| Ventajas | "Velocidad de transformación"; "Baja propagación de errores" | "Alta difusión"; "Inmunidad a la manipulación" |
| Desventajas | "Baja difusión"; susceptibilidad a inserciones o modificaciones | "Lentitud del cifrado"; "Propagación de errores" |
| Ejemplo | Sustitución simple | Transposición de columnas |

## Criterio de decisión

Depende de qué se prioriza: velocidad y tolerancia a errores (flujo) o difusión y resistencia a manipulación (bloque). "La mayorías de los algoritmos de cifrado simétricos modernos son cifrados de bloques", con tamaños de 64 bits para DES y 128 bits para AES. Un tema asociado es la maleabilidad: un algoritmo "es maleable si las transformaciones en el texto cifrado producen cambios significativos en el texto plano", y "La mayoría de los cifrados de estructura de bloques modernos no son maleables".

## Cuándo elegir cada uno

- Flujo: cuando se necesita velocidad y los errores de canal son frecuentes.
- Bloque: cuando se necesita resistencia a modificaciones, el caso común hoy.

## Relacionado

[[modelos/aes]] · [[comparativas/modos-de-operacion-ecb-cbc-cfb]] · [[modelos/one-time-pad]]

## Procedencia

- **Tabla** — cripto-fs4 p.49 · p.50 · p.51
- **Criterio de decisión** — cripto-fs4 p.49 · p.52 · p.53
- **Cuándo elegir cada uno** — cripto-fs4 p.50 · p.51 · incluye comentario del sistema
