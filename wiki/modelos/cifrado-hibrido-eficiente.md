---
id: aspectos-de-seguridad-informatica/modelos/cifrado-hibrido-eficiente
tipo: modelo
tema: criptografia
fuentes: [cripto-complemento p.10, cripto-complemento p.11, cripto-complemento p.13]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo de encriptación y desencriptación eficiente

Cifrar todo un mensaje con un algoritmo asimétrico es lento. El modelo eficiente usa cada familia donde rinde mejor: cifrado simétrico para el mensaje y asimétrico para proteger la clave.

## Qué modela

Una clave simétrica de "una sola vez" cifra el mensaje (encriptación simétrica), y esa clave se encripta con criptografía asimétrica. Lo que se envía es el mensaje encriptado junto con la clave simétrica encriptada: "Mensaje encriptado y listo para ser enviado". El receptor invierte el camino: primero desencripta la clave simétrica con su clave asimétrica y luego el mensaje.

## Axiomas

La fuente fija qué se obtiene. Con el cifrado eficiente: "Obtengo CONFIDENCIALIDAD y AUTENTICACIÓN". Al sumarle firma digital: "Obtengo CONFIDENCIALIDAD, AUTENTICACIÓN e INTEGRIDAD, lo que brinda NO REPUDIO".

## Limitaciones

El modelo supone que la clave pública del otro es auténtica; la fuente no trata cómo se verifica esa autenticidad, que se resuelve en otros módulos. Es una limitación del sistema, no de la clase.

## Críticas

La clave simétrica es "de una sola vez": si se reutilizara, comprometerla expondría todos los mensajes que cifró.

## Relacionado

[[comparativas/cifrado-simetrico-vs-asimetrico]] · [[modelos/firma-digital]]

## Procedencia

- **Qué modela** — cripto-complemento p.10 · p.11
- **Axiomas** — cripto-complemento p.10 · p.13
- **Limitaciones** — sin cita: comentario del sistema
- **Críticas** — cripto-complemento p.10 · incluye comentario del sistema
