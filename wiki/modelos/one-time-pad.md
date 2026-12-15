---
id: aspectos-de-seguridad-informatica/modelos/one-time-pad
tipo: modelo
tema: criptografia
fuentes: [cripto-fs4 p.37, cripto-fs4 p.38, cripto-fs4 p.39, cripto-fs4 p.40, cripto-fs4 p.41, cripto-fs4 p.42, cripto-fs4 p.43]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo del one-time pad

El one-time pad es el único cifrado teóricamente perfecto, y a la vez inútil de forma directa por el problema de distribuir las claves. Su aproximación con generadores pseudoaleatorios es la base de los cifrados de flujo.

## Qué modela

Inventado por Miller (1882) y por Vernam y Mauborgne (1917), "es un cifrado teóricamente perfecto". La idea: "usar una clave que tenga la misma longitud que el texto plano, y usarlo solo una vez" y hacer un XOR entre la clave y el texto plano. Ejemplo: texto plano 10110010111001, clave 11010001010100, texto cifrado 01100011101101.

## Axiomas

Es perfecto porque, al interceptar el texto cifrado, "Cada texto plano posible podría ser la imagen previa de ese texto cifrado bajo una clave plausible", así que "no es posible reducir el espacio de búsqueda". La clave debe ser al azar. Shannon: la perfección requiere tantas claves como textos planos.

## Limitaciones

"El problema principal con el 'One-Time Pad' es práctico, en lugar de teórico": la distribución de claves. "Si el emisor y el receptor ya tienen un canal seguro, ¿por qué necesitan la clave?". Además requiere "tantas claves como texto plano".

## Críticas

La aproximación con un generador de números aleatorios (PRNG) y una semilla funciona porque la secuencia "puede tener un período muy largo", pero "Es susceptible de comprometerse por alguien que conoce el algoritmo y la semilla". El cifrado de Vernam es la variante para computadoras.

## Relacionado

[[comparativas/rompible-fuerte-y-perfecto]] · [[comparativas/cifrado-de-flujo-vs-de-bloque]] · [[comparativas/numero-de-claves-simetrico-vs-asimetrico]]

## Procedencia

- **Qué modela** — cripto-fs4 p.38
- **Axiomas** — cripto-fs4 p.37 · p.39
- **Limitaciones** — cripto-fs4 p.40 · p.43
- **Críticas** — cripto-fs4 p.41 · p.42
