---
id: aspectos-de-seguridad-informatica/comparativas/cifrado-simetrico-vs-asimetrico
tipo: comparativa
tema: criptografia
fuentes: [cripto-complemento p.3, cripto-complemento p.5, cripto-complemento p.6, cripto-complemento p.7, cripto-complemento p.8]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Cifrado simétrico vs asimétrico

Toda la criptografía de datos de la clase se apoya en dos familias de algoritmos. La diferencia está en cuántas claves usan, y de eso dependen qué propiedades de seguridad se obtienen y cómo se distribuyen las claves.

## Tabla

| Criterio | Simétrico | Asimétrico |
|---|---|---|
| Claves | "la misma clave privada para encriptar y desencriptar" | "dos claves: una privada y otra pública" |
| Relación entre claves | Una sola clave compartida | "A partir de la clave privada se genera la clave pública"; "A partir de la clave pública NO SE PUEDE deducir la clave privada" |
| Propiedades | "CONFIDENCIALIDAD" y "AUTORÍA / AUTENTICACIÓN" | Dos modos: "CONFIDENCIALIDAD" o "AUTORÍA / AUTENTICACIÓN" |
| Ejemplo | DES (Data Encryption Standard) | RSA (Rivest, Shamir y Adleman) |

## Criterio de decisión

Lo que define la elección es cómo se reparten las claves. Con simétrico, ambas partes deben compartir la misma clave. Con asimétrico, la clave pública se puede difundir y la privada nunca sale. En modo confidencialidad se cifra con la clave pública del receptor y se descifra con su clave privada; en modo autenticación se cifra con la clave privada del emisor y se descifra con su clave pública. Para obtener ambas propiedades a la vez se encadenan dos cifrados, "Modo Confidencialidad y Autenticación".

## Cuándo elegir cada uno

- Simétrico: para cifrar el contenido de mensajes grandes, donde la velocidad importa.
- Asimétrico: para intercambiar claves, autenticar al emisor y firmar. La fuente los combina en [[modelos/cifrado-hibrido-eficiente]].

## Relacionado

[[modelos/cifrado-hibrido-eficiente]] · [[modelos/firma-digital]]

## Procedencia

- **Tabla** — cripto-complemento p.3 · p.5
- **Criterio de decisión** — cripto-complemento p.6 · p.7 · p.8
- **Cuándo elegir cada uno** — cripto-complemento p.10 · incluye comentario del sistema
