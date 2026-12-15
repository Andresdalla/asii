---
id: aspectos-de-seguridad-informatica/comparativas/algoritmos-criptograficos-mencionados
tipo: comparativa
tema: criptografia
fuentes: [cripto-fs4 p.95, cripto-fs4 p.96, cripto-fs4 p.97]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Algoritmos criptográficos mencionados y no desarrollados

Además de AES y RSA, la clase nombra otros algoritmos sin desarrollarlos. Esta tabla los ordena para saber qué es cada uno y cuál quedó obsoleto.

## Tabla

| Algoritmo | Tipo | Descripción de la fuente |
|---|---|---|
| DES / 3DES | Simétrico | "Estándar antiguo que fue reemplazado por AES debido a vulnerabilidades" |
| Blowfish | Simétrico | "ultrarrápido y de dominio público", bloques de 64 bits |
| Twofish | Simétrico | Sucesor de Blowfish, bloques de 128 bits |
| RC4, RC5, RC6 | Simétrico | RC4 de flujo, "muy usado en redes Wi-Fi (WEP/WPA), pero actualmente está obsoleto" |
| MAC | Autenticación | "garantizar la autenticidad y la integridad de un mensaje" |
| ECC | Asimétrico | "el mismo nivel de seguridad que RSA pero con claves mucho más pequeñas" |
| ECDSA | Firma | Usa ECC "para autenticar usuarios, firmar datos y verificar mensajes" |
| DSA | Firma | "Utilizado específicamente para la generación de firmas digitales" |

## Criterio de decisión

La fuente aclara que ECC "No es un algoritmo único, sino un marco de trabajo", y que ECDSA es el algoritmo específico que lo usa. El criterio de uso: preferir algoritmos vigentes; DES y RC4 son legado.

## Cuándo elegir cada uno

ECDSA se usa en SSL/TLS, blockchain y criptomonedas. Para cifrado simétrico actual, AES; ver [[modelos/aes]].

## Relacionado

[[modelos/aes]] · [[modelos/rsa-y-autenticacion-con-clave-publica]] · [[modelos/firma-digital]]

## Procedencia

- **Tabla** — cripto-fs4 p.96 · p.97
- **Criterio de decisión** — cripto-fs4 p.97
- **Cuándo elegir cada uno** — cripto-fs4 p.97 · p.95
