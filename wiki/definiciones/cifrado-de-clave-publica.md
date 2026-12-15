---
id: aspectos-de-seguridad-informatica/definiciones/cifrado-de-clave-publica
tipo: definicion
tema: criptografia
fuentes: [cripto-fs4 p.56, cripto-fs4 p.84, cripto-fs4 p.85, cripto-fs4 p.86, cripto-fs4 p.87, cripto-fs4 p.88, cripto-fs4 p.89, cripto-fs4 p.91]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Definición de cifrado de clave pública y función unidireccional

El cifrado de clave pública usa claves distintas para cifrar y descifrar. Su base matemática es la función unidireccional: fácil de calcular, muy difícil de invertir.

## Enunciado

"Usa una clave divulgada públicamente para cifrar y una clave secreta para descifrar." Cada sujeto S tiene una clave pública y una privada, y "Cualquier persona que desee enviar un mensaje M confidencialmente a S envía {M} Ks. Solo el titular de Ks¯¹ puede descifrar este mensaje." La base: "la identificación de una función unidireccional: fácil de calcular, pero difícil de invertir sin información adicional".

## Ejemplo

"Es fácil multiplicar dos número primos grandes p1 y p2. Sin embargo, es muy difícil factorizar p1p2 para recuperar p1 y p2." Otras fuentes de funciones así son los problemas NP-completos: Merkle y Hellman propusieron un sistema basado en el problema de la mochila, "teóricamente muy seguro, pero tiene muchas debilidades prácticas".

## Contraejemplo

El cifrado de clave pública no es eficiente: "puede tomar 10.000 veces más tiempo para realizar el mismo cifrado que con el cifrado simétrico". Por eso "La encriptación simétrica sigue siendo el caballo de batalla del cifrado comercial".

## Confusiones frecuentes

Diffie y Hellman propusieron la idea en 1975, pero se reveló en 1997 que el GCHQ británico la había desarrollado a principios de los 70 como "cifrado no secreto". En RSA el cifrado y el descifrado son intercambiables y cualquiera de las claves sirve para cada función, pero "no es cierto para la mayoría de los sistemas".

## Relacionado

[[modelos/rsa-y-autenticacion-con-clave-publica]] · [[comparativas/numero-de-claves-simetrico-vs-asimetrico]] · [[modelos/diffie-hellman]]

## Procedencia

- **Enunciado** — cripto-fs4 p.56 · p.85 · p.87
- **Ejemplo** — cripto-fs4 p.87 · p.91
- **Contraejemplo** — cripto-fs4 p.88 · p.89
- **Confusiones frecuentes** — cripto-fs4 p.84 · p.86
