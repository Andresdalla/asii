---
id: aspectos-de-seguridad-informatica/comparativas/modos-de-operacion-ecb-cbc-cfb
tipo: comparativa
tema: criptografia
fuentes: [cripto-fs4 p.73, cripto-fs4 p.74, cripto-fs4 p.75, cripto-fs4 p.76, cripto-fs4 p.77, cripto-fs4 p.78, cripto-fs4 p.80, cripto-fs4 p.81, cripto-fs4 p.82]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modos de operación: ECB, CBC y CFB

Un cifrado de bloque solo cifra un bloque. El modo de operación define cómo se encadenan los bloques, y de esa elección depende cuánta regularidad queda visible en el texto cifrado.

## Tabla

| Modo | Cómo funciona | Debilidad |
|---|---|---|
| ECB | "cifrar (con la misma clave) cada bloque en el texto plano" | "Los bloques idénticos en el texto plano producen bloques idénticos en el texto cifrado" |
| CBC | "se hace un XOR de cada bloque de texto plano sucesivo con el bloque de texto cifrado anterior y luego se encripta", con un vector de inicialización (IV) | Permite detectar el primer bloque que cambió y, con dos bloques cifrados idénticos, hay "Fuga de contenido" |
| CFB | Modo de generación de flujo de claves: "a cada byte de entrada se le hace el XOR con el primer bloque de la salida anterior" | Usa el cifrado como generador pseudoaleatorio |

## Criterio de decisión

Lo que importa es ocultar la regularidad: "Un uso ingenuo de la encriptación como en el 'Electronic Code Book' deja demasiada regularidad en el texto cifrado". CBC encadena bloques para ocultarla, y los modos de flujo de claves usan el cifrado para generar bits que "aparecen aleatoriamente en un modo reproducible". En redes, el cifrado por bloques se aplica a paquetes con relleno (padding) y modos como CBC, ECB o GCM, y hoy incluye "cifrado autenticado" (AEAD).

## Cuándo elegir cada uno

ECB no se debería usar para datos con estructura. CBC mejora ECB pero no es perfecto. En comunicaciones modernas se prefiere el cifrado autenticado, que además garantiza que el paquete no fue alterado.

## Relacionado

[[modelos/aes]] · [[comparativas/cifrado-de-flujo-vs-de-bloque]]

## Procedencia

- **Tabla** — cripto-fs4 p.73 · p.74 · p.75 · p.77
- **Criterio de decisión** — cripto-fs4 p.76 · p.78 · p.82
- **Cuándo elegir cada uno** — cripto-fs4 p.75 · p.82 · incluye comentario del sistema
