---
id: aspectos-de-seguridad-informatica/comparativas/numero-de-claves-simetrico-vs-asimetrico
tipo: comparativa
tema: criptografia
fuentes: [cripto-fs4 p.55, cripto-fs4 p.56, cripto-fs4 p.57, cripto-fs4 p.58, cripto-fs4 p.59, cripto-fs4 p.60]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Cuántas claves necesita el cifrado simétrico y el asimétrico

Los dos enfoques enfrentan los mismos desafíos, distribución y gestión de claves, pero escalan distinto con la cantidad de usuarios. Esa diferencia es la razón histórica de la criptografía de clave pública.

## Tabla

| Criterio | Simétrico | Asimétrico |
|---|---|---|
| Claves para n usuarios | "1 + 2 + . . . + (n – 1) = n (n – 1) / 2", orden O(n²) | "2n claves, que es O(n)"; hasta 4n con pares separados para confidencialidad y firma |
| Qué comparte cada par | Una clave secreta por cada par de usuarios | Cada usuario tiene su par público/privado |
| Características de la clave | "texto de K-bits generada al azar", "fácil de generar" | "estructura especial (por ejemplo, son números primos grandes)" y "caros de generar" |
| Tamaño | Una clave simétrica de 128 bits | Puede ser equivalente a una pública de 3000 bits |

## Criterio de decisión

Lo que decide es la escala y la distribución. El asimétrico "resuelve en gran medida el problema de distribución de claves", porque cualquiera puede cifrar para S con su clave pública, y solo el titular de la privada descifra. Los tamaños de clave "no son comparables" entre los dos enfoques.

## Cuándo elegir cada uno

Con pocos usuarios, el simétrico es suficiente y mucho más rápido. Con muchos o con desconocidos, el asimétrico evita la explosión de claves compartidas. En la práctica se combinan, ver [[modelos/cifrado-hibrido-eficiente]].

## Relacionado

[[comparativas/cifrado-simetrico-vs-asimetrico]] · [[definiciones/cifrado-de-clave-publica]] · [[practicas/intercambio-de-claves-con-clave-publica]]

## Procedencia

- **Tabla** — cripto-fs4 p.57 · p.58 · p.59
- **Criterio de decisión** — cripto-fs4 p.55 · p.56 · p.60
- **Cuándo elegir cada uno** — cripto-fs4 p.88 · incluye comentario del sistema
