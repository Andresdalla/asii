---
id: aspectos-de-seguridad-informatica/definiciones/cifrado-y-notacion-criptografica
tipo: definicion
tema: criptografia
fuentes: [cripto-fs4 p.8, cripto-fs4 p.9, cripto-fs4 p.10, cripto-fs4 p.11, cripto-fs4 p.12, cripto-fs4 p.13]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Definición de cifrado, descifrado y notación criptográfica

Toda la criptografía de la clase se escribe con unas pocas funciones. Fijar la notación evita confundir la regla de cifrado con la clave y distingue algoritmos simétricos de asimétricos.

## Enunciado

El cifrado y el descifrado son funciones que transforman un texto en otro: "C = E (P) y P = D (C)", donde C es el texto cifrado, E la regla de cifrado, D la de descifrado y P el texto claro, con "P = D (E (P) )". Con clave: "C = E (P, KE) y P = D (C, KD)". La clasificación: "Si KE = KD, entonces el algoritmo es llamado simétrico. Si no, entonces es llamado asimétrico." Y "Un algoritmo que no utiliza una clave se denomina cifrado sin clave."

## Notación

Se usa {P}K para denotar E (P, K): "P = D (E (P, KE), KD) = {{P}KE } KD". Es apropiado porque en muchos sistemas comerciales "el mismo algoritmo se usa tanto para cifrado como para descifrado (es decir, el algoritmo es su propio inverso)".

## Ejemplo

El propósito del cifrado "es hacer que el mensaje sea menos útil / significativo para cualquier espía". En el cuento de Poe de la clase, el criptograma se resuelve analizando la frecuencia de caracteres contra la del idioma inglés.

## Contraejemplo

Un cifrado sin clave no es simétrico ni asimétrico: depende solo del secreto del algoritmo, que es lo que la clase desaconseja, ver [[practicas/no-inventar-criptografia]].

## Confusiones frecuentes

"La redundancia es enemiga del cifrado seguro porque proporciona influencia al atacante." Y descifrar es, en términos de teoría de la información, un intento de recuperar un mensaje de un canal ruidoso.

## Relacionado

[[comparativas/cifrado-simetrico-vs-asimetrico]] · [[comparativas/rompible-fuerte-y-perfecto]] · [[definiciones/tipos-de-ataque-criptoanalitico]]

## Procedencia

- **Enunciado** — cripto-fs4 p.11 · p.12
- **Notación** — cripto-fs4 p.13
- **Ejemplo** — cripto-fs4 p.3 · p.5 · p.8
- **Contraejemplo** — cripto-fs4 p.12 · incluye comentario del sistema
- **Confusiones frecuentes** — cripto-fs4 p.9 · p.10
