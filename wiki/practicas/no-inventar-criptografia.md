---
id: aspectos-de-seguridad-informatica/practicas/no-inventar-criptografia
tipo: practica
tema: criptografia
fuentes: [cripto-fs4 p.17, cripto-fs4 p.18]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# No inventar tu propia criptografía

La regla de oro de la criptografía aplicada es usar algoritmos conocidos y probados. Inventar uno propio "siempre sale mal".

## Qué es

Los algoritmos válidos "Se basan en las matemáticas", "Utilizan bibliotecas que implementan algoritmos open source conocidos", "Han sido analizado por expertos competentes" y "Han resistido la prueba del tiempo". Lo contrario: "No es para nada razonable, tratar de inventar su propio algoritmo de cifrado ad-hoc, porque siempre sale mal."

## Cuándo aplica

Siempre. "Hacer un algoritmo de cifrado resistente requiere conocimientos profundos de matemática y es una tarea muy difícil, por eso hay tan pocos". Los existentes "han sido revisados durante décadas por cientos de expertos que han buscado romperlos, sin éxito".

## Cuándo NO aplica

La regla no exime de usar bien lo estándar: los problemas suelen estar en implementación, entorno o uso, que la clase incluye en las tareas del criptoanalista ("Encontrar las debilidades en la implementación o en entorno o el uso de la encriptación").

## Antipatrón

Seguridad por oscuridad. En la clase de definiciones, proteger un archivo con una "Contraseña en el archivo" aparece como el ejemplo de seguridad por obscuridad, a diferencia de la criptografía.

## Relacionado

[[comparativas/rompible-fuerte-y-perfecto]] · [[modelos/aes]] · [[definiciones/tipos-de-ataque-criptoanalitico]]

## Procedencia

- **Qué es** — cripto-fs4 p.17 · p.18
- **Cuándo aplica** — cripto-fs4 p.18
- **Cuándo NO aplica** — cripto-fs4 p.14
- **Antipatrón** — definiciones-fs1 p.35
