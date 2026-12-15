---
id: aspectos-de-seguridad-informatica/practicas/confianza-en-ca-y-firma-de-aplicaciones
tipo: practica
tema: criptografia
fuentes: [cripto-fs4 p.151, cripto-fs4 p.152, cripto-fs4 p.155, cripto-fs4 p.156, cripto-fs4 p.157, cripto-fs4 p.158, cripto-fs4 p.159]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Confianza en autoridades de certificación y firma de aplicaciones

La confianza digital se puede inspeccionar en el propio teléfono. La práctica revisa qué autoridades se aceptan, qué implica agregar una y cómo el sistema verifica que una app es auténtica.

## Qué es

La comunicación segura tiene cuatro propiedades: autenticación de ambas partes (certificado de la CA, y mTLS si el cliente también se autentica), integridad con hash, confidencialidad con cifrado de extremo a extremo e imposibilidad de suprimir mensajes. Esta última se aclara: "Es importante diferenciar entre inmutabilidad en tránsito y persistencia". Android e iOS exigen apps "firmadas digitalmente antes de poder instalarse o publicarse", con un Keystore en Android y un certificado del Apple Developer Program en iOS.

## Cuándo aplica

Para verificar el origen de lo que se instala: el sistema "verifica matemáticamente esta firma", que "garantiza que la app fue publicada efectivamente por el fabricante o desarrollador legítimo" y que nadie alteró el código. Si la firma falta o no coincide, "el sistema operativo bloqueará la instalación". Se puede ver la lista de CA preinstaladas en Configuración.

## Cuándo NO aplica

La firma no dice que la app sea inocua, solo quién la publicó y que no cambió. Una lectura del sistema.

## Antipatrón

Instalar un certificado de CA adicional sin entender el efecto: "estás rompiendo el modelo de confianza estándar", porque el nuevo certificado "tiene el poder de emitir certificados válidos para cualquier sitio web", y el administrador "teóricamente" puede leer todo el tráfico cifrado.

## Relacionado

[[frameworks/pki-y-certificados-x509]] · [[definiciones/propiedades-de-la-firma-digital]] · [[comparativas/ssh-tls-https-e-ipsec]]

## Procedencia

- **Qué es** — cripto-fs4 p.152 · p.155
- **Cuándo aplica** — cripto-fs4 p.157 · p.159
- **Cuándo NO aplica** — cripto-fs4 p.159 · incluye comentario del sistema
- **Antipatrón** — cripto-fs4 p.158
