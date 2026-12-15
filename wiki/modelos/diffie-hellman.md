---
id: aspectos-de-seguridad-informatica/modelos/diffie-hellman
tipo: modelo
tema: criptografia
fuentes: [cripto-fs4 p.105, cripto-fs4 p.106, cripto-fs4 p.107, cripto-fs4 p.108, cripto-fs4 p.109]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo de intercambio de claves de Diffie-Hellman

Diffie-Hellman permite que dos partes acuerden un secreto compartido sobre un canal inseguro sin haberlo intercambiado antes. Es el primer método práctico para ese problema y sigue en uso.

## Qué modela

"El protocolo de acuerdo de clave Diffie-Hellman (1976) fue el primer método práctico para establecer un secreto compartido sobre un canal de comunicación no seguro." El objetivo es acordar una clave para cifrado simétrico "de tal manera que un espía no puede obtener la clave". Es anterior a la criptografía de clave pública.

## Axiomas

Alice y Bob acuerdan un primo "p" y una base "g"; cada uno elige un número secreto, "a" y "b", y se envían un valor derivado; ambos calculan el mismo número, que usan como clave. "p y g no necesitan ser protegidos". Ejemplo: con p = 23 y g = 5, a = 6 y b = 15, "2 es el secreto compartido". Las fórmulas no aparecen en el texto extraído de la fuente.

## Limitaciones

"Claramente, se requieren valores de a, b y p mucho más grandes." Con un primo de unos 300 dígitos y secretos de al menos 100 dígitos, descubrir el secreto "tomaría más tiempo que la vida del universo", por el problema del logaritmo discreto. La fuente no trata la autenticación de las partes, una limitación del sistema que se resuelve con certificados.

## Críticas

Responde cómo acordar un valor "cuando todos sus mensajes pueden ser escuchados por un espía", y "Con entradas suficientemente grandes, Diffie-Hellman es muy seguro". Complementa [[practicas/intercambio-de-claves-con-clave-publica]].

## Relacionado

[[practicas/intercambio-de-claves-con-clave-publica]] · [[definiciones/cifrado-de-clave-publica]] · [[frameworks/pki-y-certificados-x509]]

## Procedencia

- **Qué modela** — cripto-fs4 p.105
- **Axiomas** — cripto-fs4 p.106 · p.107
- **Limitaciones** — cripto-fs4 p.107 · p.108 · incluye comentario del sistema
- **Críticas** — cripto-fs4 p.109
