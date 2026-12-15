---
id: aspectos-de-seguridad-informatica/modelos/firma-digital
tipo: modelo
tema: criptografia
fuentes: [cripto-complemento p.12, cripto-complemento p.13, cripto-complemento p.14, cripto-complemento p.15]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo de la firma digital

La firma digital agrega integridad y no repudio a lo que el cifrado ya da. Su mecanismo es pequeño: se firma un resumen del mensaje, no el mensaje entero.

## Qué modela

Para firmar, se computa el hash del mensaje, que da una cadena de hash, y esa cadena se encripta con la clave privada del firmante mediante encriptación asimétrica. El resultado es la "Firma Digital". Para verificar, el receptor recomputa el hash del mensaje recibido y desencripta la firma con la clave pública del emisor para obtener la "Cadena de HASH Original".

## Axiomas

La regla de verificación es una comparación: "Comparo las dos cadenas de HASH, si son igual, el Mensaje está INTEGRO". Combinada con el cifrado eficiente, el mensaje firmado y encriptado entrega "CONFIDENCIALIDAD, AUTENTICACIÓN e INTEGRIDAD, lo que brinda NO REPUDIO".

## Limitaciones

Si las dos cadenas no coinciden, el modelo solo dice que el mensaje o la firma cambiaron, no cuál de los dos. Tampoco prueba que la clave pública pertenezca a quien dice ser. Ambas son lecturas del sistema.

## Críticas

Firmar el hash en vez del mensaje es lo que hace práctica la firma, porque el hash es corto y el cifrado asimétrico es lento.

## Relacionado

[[comparativas/cifrado-simetrico-vs-asimetrico]] · [[modelos/cifrado-hibrido-eficiente]]

## Procedencia

- **Qué modela** — cripto-complemento p.12 · p.14 · p.15
- **Axiomas** — cripto-complemento p.13 · p.15
- **Limitaciones** — sin cita: comentario del sistema
- **Críticas** — sin cita: comentario del sistema
