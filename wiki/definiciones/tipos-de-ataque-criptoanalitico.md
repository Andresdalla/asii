---
id: aspectos-de-seguridad-informatica/definiciones/tipos-de-ataque-criptoanalitico
tipo: definicion
tema: criptografia
fuentes: [cripto-fs4 p.14, cripto-fs4 p.15, cripto-fs4 p.32, cripto-fs4 p.33, cripto-fs4 p.34, cripto-fs4 p.36]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Definición de criptoanálisis y tipos de ataque

El criptoanálisis reduce la incertidumbre sobre el texto plano usando toda la información disponible. Los ataques se clasifican por lo que el atacante conoce.

## Enunciado

"La tarea de criptoanálisis es reducir la incertidumbre en el mensaje (texto plano) usando toda la información disponible." Cinco tipos según la información: "Solo texto cifrado", "Texto plano conocido", "Texto plano elegido", "Texto plano elegido adaptable" y "Texto cifrado elegido". Un analista puede romper un mensaje, reconocer patrones, inferir significado "sin romper el algoritmo", denunciar la clave o "Encontrar debilidades en el algoritmo, sin necesariamente habiendo interceptado cualquier mensaje".

## Ejemplo

El ejemplo de la clase: un criptograma de tres letras "xyy" con sustitución da 26³ = 17576 descifrados posibles; si es sustitución simple baja a 26 * 25 = 650; y si además es una palabra inglesa, "Alrededor de 40". Cada dato reduce el espacio de búsqueda.

## Contraejemplo

Un cifrado perfecto no deja reducir ese espacio ni con el texto cifrado ni con el algoritmo: [[modelos/one-time-pad]].

## Confusiones frecuentes

Texto plano conocido y texto plano elegido se confunden: en el primero el atacante tiene pares ya existentes; en el segundo puede provocar que se cifren mensajes a su elección. El analista usa mensajes cifrados, algoritmos conocidos, propiedades de los lenguajes, computadoras, "Ingenio y suerte".

## Relacionado

[[comparativas/rompible-fuerte-y-perfecto]] · [[comparativas/sustitucion-vs-transposicion]]

## Procedencia

- **Enunciado** — cripto-fs4 p.14 · p.32 · p.36
- **Ejemplo** — cripto-fs4 p.34
- **Contraejemplo** — cripto-fs4 p.35
- **Confusiones frecuentes** — cripto-fs4 p.15 · p.32
