---
id: aspectos-de-seguridad-informatica/definiciones/principio-de-minimo-privilegio
tipo: definicion
tema: control-de-acceso
fuentes: [accesos-fs3 p.25, accesos-fs3 p.28, accesos-fs3 p.115, accesos-fs3 p.123]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Definición del principio de mínimo privilegio

El mínimo privilegio es la regla que limita el daño de una credencial robada o de un error: nadie recibe más acceso del que su trabajo requiere. Aparece en los modelos de confidencialidad y en Zero Trust.

## Enunciado

"Cualquier persona debe tener acceso a la cantidad mínima de información necesaria para poder hacer su trabajo". Por eso "Una persona debe recibir la autorización mínima para realizar el trabajo asignado". En Zero Trust: "Los usuarios solo reciben el acceso estrictamente necesario para realizar su función específica, limitando el movimiento lateral de posibles atacantes".

## Ejemplo

Las categorías de necesidad de saber: "incluso dentro de un determinado nivel de seguridad (como Súper Seguro), no todos necesitan saber todo". En la práctica moderna, "Los usuarios operan con privilegios cero por defecto" y los elevados "se activan solo por el tiempo necesario y luego expiran".

## Contraejemplo

Un administrador con privilegios permanentes sobre todos los sistemas viola el principio. En RBAC estático, un rol "Contador_Senior" que entra siempre, sin condiciones de hora o ubicación, también lo viola en la práctica.

## Confusiones frecuentes

No es lo mismo que el nivel de autorización: el nivel dice cuánto se puede ver, el mínimo privilegio dice cuánto se debe ver. Su implementación moderna está en [[practicas/iam-con-minimo-privilegio-y-zero-trust]].

## Relacionado

[[modelos/etiquetas-de-sensibilidad-y-autorizacion]] · [[modelos/zero-trust]] · [[practicas/iam-con-minimo-privilegio-y-zero-trust]]

## Procedencia

- **Enunciado** — accesos-fs3 p.25 · p.28 · p.115
- **Ejemplo** — accesos-fs3 p.25 · p.123
- **Contraejemplo** — accesos-fs3 p.111 · incluye comentario del sistema
- **Confusiones frecuentes** — accesos-fs3 p.24 · incluye comentario del sistema
