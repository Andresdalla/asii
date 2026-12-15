---
id: aspectos-de-seguridad-informatica/practicas/intercambio-de-claves-con-clave-publica
tipo: practica
tema: criptografia
fuentes: [cripto-fs4 p.99, cripto-fs4 p.100, cripto-fs4 p.101, cripto-fs4 p.102, cripto-fs4 p.103]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Intercambio de claves con clave pública

Acordar una clave secreta con alguien desconocido es el problema de la situación de mutua sospecha. La clase lo resuelve en tres intentos, y solo el tercero funciona.

## Qué es

Presentar la declaración de impuestos en línea, enviar la tarjeta a un sitio de compras o intercambiar correo cifrado son casos de "situación de mutua sospecha". Intento 1: S cifra la clave K con su propia clave privada. Falla: "Cualquier espía puede interceptar el mensaje y descifrar utilizando la clave pública de S para recuperar K". Intento 2: S cifra con la clave pública de R. Falla: "R no tiene ninguna garantía de que el mensaje realmente haya llegado de S". Intento 3: encriptaciones anidadas.

## Cuándo aplica

El tercer intento da las dos garantías: "nadie más que R puede descifrar el mensaje, la confidencialidad está asegurada" y "Nadie más que S podría haber realizado el cifrado interno, por lo que se logra la autenticación". Conclusión: "El intercambio de claves requiere tanto la confidencialidad como la autenticación".

## Cuándo NO aplica

No elimina la necesidad de confiar en las claves públicas. La noción de encriptaciones anidadas "es muy útil en una variedad de protocolos criptográficos", pero se debe hacer "con cuidado". La clase pregunta si se podrían hacer en el otro orden, sin dar la respuesta en el texto.

## Antipatrón

Cifrar una clave solo con la clave privada o solo con la pública del destinatario: cada intento da una sola propiedad. Otra alternativa es [[modelos/diffie-hellman]], que no usa cifrado de clave pública.

## Relacionado

[[modelos/rsa-y-autenticacion-con-clave-publica]] · [[modelos/cifrado-hibrido-eficiente]] · [[modelos/diffie-hellman]]

## Procedencia

- **Qué es** — cripto-fs4 p.99 · p.100 · p.101
- **Cuándo aplica** — cripto-fs4 p.102 · p.103
- **Cuándo NO aplica** — cripto-fs4 p.102 · p.103
- **Antipatrón** — cripto-fs4 p.100 · p.101 · incluye comentario del sistema
