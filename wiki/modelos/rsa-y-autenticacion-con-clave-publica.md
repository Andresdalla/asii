---
id: aspectos-de-seguridad-informatica/modelos/rsa-y-autenticacion-con-clave-publica
tipo: modelo
tema: criptografia
fuentes: [cripto-fs4 p.90, cripto-fs4 p.92, cripto-fs4 p.93, cripto-fs4 p.94]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo de RSA y autenticación con clave pública

RSA es el sistema de clave pública más utilizado y tiene una particularidad: sus claves son intercambiables. De ahí sale la distinción entre privacidad y autenticación con claves asimétricas.

## Qué modela

"El algoritmo Rivest-Shamir-Adelman (RSA) se basa en la dificultad de factorizar grandes números." Usa dos claves, e y d. Un interceptor "tendría que factorizar" el módulo para recuperar el texto plano, mientras que el receptor legítimo sabe d y calcula el descifrado, "que es mucho más fácil". Las fórmulas exactas no figuran en el texto extraído de la fuente.

## Axiomas

Cifrar con la clave pública de A es privacidad: "Nadie que haya interceptado el mensaje podría leerlo", pero A "No puede estar seguro de que realmente venga de B". Cifrar con la clave privada de B es autenticación: "A está seguro de que se originó con B", pero "alguien que intercepte el mensaje podría leerlo". Conclusión: "el cifrado con la clave pública es una transformación de la privacidad, pero no una transformación de la autenticidad" y viceversa.

## Limitaciones

Esa doble función "solo funciona en RSA": en otros sistemas "se necesitan dos pares de claves: Un par para la privacidad y otro para 'firmarlo'". La clase resume: "Un cifrado de clave pública se puede utilizar para la autenticidad o para la privacidad pero no para ambos a la vez."

## Críticas

Para obtener ambas se anidan los cifrados, ver [[practicas/intercambio-de-claves-con-clave-publica]] y [[modelos/firma-digital]].

## Relacionado

[[definiciones/cifrado-de-clave-publica]] · [[comparativas/cifrado-simetrico-vs-asimetrico]]

## Procedencia

- **Qué modela** — cripto-fs4 p.90
- **Axiomas** — cripto-fs4 p.92 · p.93
- **Limitaciones** — cripto-fs4 p.93 · p.94
- **Críticas** — cripto-fs4 p.102 · incluye comentario del sistema
