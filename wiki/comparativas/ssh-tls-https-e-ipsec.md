---
id: aspectos-de-seguridad-informatica/comparativas/ssh-tls-https-e-ipsec
tipo: comparativa
tema: criptografia
fuentes: [cripto-fs4 p.140, cripto-fs4 p.141, cripto-fs4 p.143, cripto-fs4 p.144, cripto-fs4 p.145, cripto-fs4 p.146, cripto-fs4 p.147, cripto-fs4 p.148, cripto-fs4 p.149]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# SSH, TLS, HTTPS e IPsec

Cuatro protocolos aplican la criptografía de la clase a comunicaciones reales. Cambian la capa en la que operan y para qué se usan.

## Tabla

| Protocolo | Qué es | Uso principal |
|---|---|---|
| SSH | "Protocolo de red criptográfico" en arquitectura cliente-servidor, puerto TCP 22 | Acceso remoto, transferencia de archivos (SFTP, SCP) y túneles |
| TLS | "Protocolo de seguridad criptográfico estándar utilizado en Internet"; versión actual TLS 1.3 | Encriptación, autenticación e integridad de comunicaciones |
| HTTPS | "la versión segura de HTTP", con certificado digital SSL/TLS | Navegación web segura |
| IPsec | "conjunto de protocolos de red que cifra y autentica paquetes", capa 3 del modelo OSI | VPN entre redes o dispositivos |

## Criterio de decisión

Lo que cambia es la capa y el alcance. TLS protege la comunicación entre aplicaciones y es la base de HTTPS. IPsec opera en la capa de red con ESP ("cifrado y autenticación"), AH ("solo verifica la integridad"), Asociación de Seguridad e intercambio de claves con IKE. Modos: túnel ("cifra tanto el paquete de datos como su encabezado original", para VPN sitio a sitio) y transporte ("Protege solo la carga útil", host a host). SSH autentica con contraseña o, "de forma más recomendada", con par de claves.

## Cuándo elegir cada uno

- SSH: administración remota y transferencia de archivos.
- TLS/HTTPS: cualquier comunicación de aplicación en Internet. El handshake acuerda el cifrado, presenta un certificado y genera una clave de sesión única.
- IPsec: VPN y protección a nivel de red.

## Relacionado

[[frameworks/pki-y-certificados-x509]] · [[modelos/cifrado-hibrido-eficiente]] · [[modelos/diffie-hellman]]

## Procedencia

- **Tabla** — cripto-fs4 p.140 · p.141 · p.143 · p.146 · p.147
- **Criterio de decisión** — cripto-fs4 p.142 · p.148 · p.149
- **Cuándo elegir cada uno** — cripto-fs4 p.141 · p.144 · p.145
