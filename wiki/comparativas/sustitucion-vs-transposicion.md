---
id: aspectos-de-seguridad-informatica/comparativas/sustitucion-vs-transposicion
tipo: comparativa
tema: criptografia
fuentes: [cripto-fs4 p.21, cripto-fs4 p.22, cripto-fs4 p.25, cripto-fs4 p.26, cripto-fs4 p.27, cripto-fs4 p.28, cripto-fs4 p.30, cripto-fs4 p.45, cripto-fs4 p.46, cripto-fs4 p.47]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Sustitución vs transposición

Sustitución y transposición son los dos bloques con los que se construye casi todo cifrado simétrico moderno. Cada uno aporta una propiedad distinta: confusión o difusión.

## Tabla

| Criterio | Sustitución | Transposición |
|---|---|---|
| Qué hace | "Cada símbolo se intercambia por otro" | "Se reorganiza el orden de los símbolos" |
| Aporta | Confusión: la información "no puede extraerse fácilmente" | Difusión: se difunde la información "ampliamente sobre el texto cifrado" |
| Variantes | Simple o mono-alfabética (César); poli-alfabética (Vigenère) | Transposición de columnas |
| Debilidad | Las redundancias del texto plano, como frecuencia de letras y di-gramas, "se reflejan en el texto cifrado" | Conserva las frecuencias de letras, pero no de di-gramas ni tri-gramas |

## Criterio de decisión

Se combinan: "casi todos los cifrados simétricos comerciales modernos utilizan alguna combinación de sustitución y transposición", llamada cifrado de producto o de cascada, "E2 (E1 (P, k1), k2)". La advertencia: "Una combinación no es necesariamente más fuerte que cualquier cifrado individualmente. Puede ser incluso más débil." Vigenère "selecciona uno de los veintiséis diferentes cifrados de César" según la clave, pero sigue siendo vulnerable al análisis estadístico.

## Cuándo elegir cada uno

No se elige uno: se usan ambos. El César tiene clave de una distancia fija y espacio de claves de 25 desplazamientos, lo que lo hace rompible trivialmente; es un ejemplo didáctico.

## Relacionado

[[comparativas/cifrado-de-flujo-vs-de-bloque]] · [[definiciones/tipos-de-ataque-criptoanalitico]] · [[modelos/aes]]

## Procedencia

- **Tabla** — cripto-fs4 p.21 · p.22 · p.25 · p.26 · p.45 · p.46
- **Criterio de decisión** — cripto-fs4 p.21 · p.30 · p.47
- **Cuándo elegir cada uno** — cripto-fs4 p.27 · incluye comentario del sistema
