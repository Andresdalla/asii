---
id: aspectos-de-seguridad-informatica/frameworks/pki-y-certificados-x509
tipo: framework
tema: criptografia
fuentes: [cripto-fs4 p.126, cripto-fs4 p.127, cripto-fs4 p.129, cripto-fs4 p.130, cripto-fs4 p.131, cripto-fs4 p.134, cripto-fs4 p.135, cripto-fs4 p.136, cripto-fs4 p.137, cripto-fs4 p.138]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Framework de infraestructura de clave pública y certificados X.509

Conocer la clave pública de alguien no alcanza: hay que saber que de verdad le pertenece. Los certificados, firmados por una autoridad, resuelven ese vínculo y sostienen la confianza en el comercio electrónico.

## Roles

"Una clave pública y la identidad de un usuario están vinculadas dentro de un certificado, firmado por una autoridad certificadora, que avala la precisión de la unión." El certificado es "el equivalente electrónico de una 'carta de introducción'". Las autoridades pueden ser fuera de línea (un notario público) o en Internet "Autoridad Raíz Certificante", como Verisign y Agesic. La pregunta que lo motiva: "¿cómo sabe A que la clave pública que B presenta es realmente la clave pública de B y no la de otra persona?"

## Artefactos

El certificado X.509v3 tiene versión, número de serie, algoritmo de firma, nombre del emisor, intervalo de validez, nombre del sujeto, clave pública del sujeto, IDs únicos opcionales, extensiones y firma ("hash encriptado de los campos 1 a 10"). Las cadenas: "Esto crea una cadena de confianza de W a Y a X", idealmente enraizada "en alguna autoridad irrecusable".

## Ceremonias

Para validar: el usuario "Obtiene la clave pública del emisor", "Verificar la firma", "Vuelva a calcular el hash y comparar" y "Verificar el intervalo de validez". El esquema "supone que Z tiene una clave pública confiable de X".

## Críticas

La confianza se hereda de la raíz: si la raíz no es confiable, toda la cadena cae. Instalar una CA adicional "rompe el modelo de confianza estándar", ver [[practicas/confianza-en-ca-y-firma-de-aplicaciones]].

## Relacionado

[[modelos/firma-digital]] · [[definiciones/funcion-hash-criptografica]] · [[comparativas/ssh-tls-https-e-ipsec]]

## Procedencia

- **Roles** — cripto-fs4 p.127 · p.129 · p.135
- **Artefactos** — cripto-fs4 p.134 · p.136 · p.137
- **Ceremonias** — cripto-fs4 p.131 · p.137
- **Críticas** — cripto-fs4 p.158 · p.138
