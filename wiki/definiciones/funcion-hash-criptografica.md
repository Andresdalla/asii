---
id: aspectos-de-seguridad-informatica/definiciones/funcion-hash-criptografica
tipo: definicion
tema: criptografia
fuentes: [cripto-fs4 p.111, cripto-fs4 p.112, cripto-fs4 p.113, cripto-fs4 p.114, cripto-fs4 p.115, cripto-fs4 p.116, cripto-fs4 p.117, cripto-fs4 p.118]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Definición de función criptográfica de hash

Una función de hash resume cualquier texto en una cadena corta de tamaño fijo. En su versión criptográfica protege la integridad: hace evidente cualquier alteración del archivo.

## Enunciado

"Una función de Hash es una función que convierte texto de tamaño variable en un pequeño 'dato', generalmente un cadena de tamaño fijo." La criptográfica agrega tres cualidades: "Es difícil construir un texto que tenga un determinado Hash", "Es difícil modificar un texto dado, sin cambiar su Hash" y "Es poco probable encontrar dos mensajes diferentes tenga en mismo Hash". El valor se llama "digest". Vocabulario: pre-imagen resistente, segunda pre-imagen resistente ("resistencia de colisión débil") y resistente a colisiones (fuerte).

## Ejemplo

Para proteger un archivo, "calcule la función de Hash h(f) y almacenar el resultado de forma segura", y cada vez que se accede "vuelva a calcular el hash" y se compara. Si coinciden, "es probable que no se hayan producido cambios". Se "sella" el archivo "para hacerlo a prueba de manipulaciones (en realidad resistente a la manipulación)".

## Contraejemplo

MD5 y SHA-1 ya no sirven: "OBSOLETO (es posible encontrar colisiones)". MD5 genera un digest de 128 bits y SHA-1 uno de 160 bits (40 dígitos hexadecimales). El hash tampoco da confidencialidad: "Las funciones de Hash usualmente se usan para la integridad, no para la confidencialidad".

## Confusiones frecuentes

Hash y HMAC no son lo mismo: HMAC "Combina una función hash (como SHA-256) con una clave secreta compartida, lo que sirve para autenticar mensajes". Alternativa moderna: SHA-3, "diseñada para ser radicalmente diferente en estructura a SHA-2". El ataque de cumpleaños explica por qué el tamaño importa: se espera una colisión tras evaluar "aproximadamente 1,25 raíz de H argumentos".

## Relacionado

[[practicas/cadena-de-custodia-e-integridad-por-hash]] · [[modelos/firma-digital]] · [[definiciones/propiedades-de-la-firma-digital]]

## Procedencia

- **Enunciado** — cripto-fs4 p.111 · p.112
- **Ejemplo** — cripto-fs4 p.114 · p.115
- **Contraejemplo** — cripto-fs4 p.116 · p.118 · p.114
- **Confusiones frecuentes** — cripto-fs4 p.113 · p.118
