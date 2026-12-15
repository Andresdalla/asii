---
id: aspectos-de-seguridad-informatica/modelos/aes
tipo: modelo
tema: criptografia
fuentes: [cripto-fs4 p.63, cripto-fs4 p.64, cripto-fs4 p.65, cripto-fs4 p.66, cripto-fs4 p.67, cripto-fs4 p.68, cripto-fs4 p.69, cripto-fs4 p.70, cripto-fs4 p.71, cripto-fs4 p.72]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo del Advanced Encryption Standard (AES)

AES es el cifrado simétrico de bloque estándar actual. Aplica rondas de sustitución y transposición sobre un estado de 4 x 4 bytes, y es el ejemplo de cómo se combinan los bloques de construcción.

## Qué modela

En 1995 el NIST buscó un algoritmo "No clasificado", "Divulgado públicamente" y "Disponible libre de regalías", de bloques de 128 bits y claves de 128, 192 y 256 bits. De 15 contendientes ganó Rijndael, de Vincent Rijmen y Joan Daemen. Es un cifrado "de bloque iterado": opera por rondas sobre un estado.

## Axiomas

"Un bloque de 128 bits está organizado como una matriz de 4 x 4 bytes llamada el 'estado'". Usa "10, 12 o 14 rondas para claves de 128, 192 y 256 bits, respectivamente". Cada ronda tiene cuatro pasos: subBytes (sustitución por una tabla de 256 elementos), shiftRows (desplaza las filas 0, 1, 2 y 3 bytes), mixColumns (multiplica cada columna por una matriz fija) y addRoundKey (XOR con una clave de ronda de 128 bits). El descifrado es el inverso, con subclaves en orden inverso, "Por esta razón, el descifrado generalmente lleva más tiempo que el cifrado".

## Limitaciones

"No se han descubierto fallas, pero eso no significa que ninguna exista." Es "bastante nuevo" frente a otros algoritmos, aunque "ha sido sometido a extenso análisis".

## Críticas

Es modular: "la longitud de la clave puede ampliarse si es necesario" y "se puede aumentar el número de rondas". AES contiene un paso de sustitución y uno de transposición, ver [[comparativas/sustitucion-vs-transposicion]].

## Relacionado

[[comparativas/modos-de-operacion-ecb-cbc-cfb]] · [[comparativas/cifrado-de-flujo-vs-de-bloque]] · [[practicas/no-inventar-criptografia]]

## Procedencia

- **Qué modela** — cripto-fs4 p.63 · p.64
- **Axiomas** — cripto-fs4 p.65 · p.66 · p.67 · p.70
- **Limitaciones** — cripto-fs4 p.71
- **Críticas** — cripto-fs4 p.68 · p.69 · p.71
