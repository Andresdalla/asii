---
id: aspectos-de-seguridad-informatica/comparativas/acl-vs-capacidades
tipo: comparativa
tema: control-de-acceso
fuentes: [accesos-fs3 p.100, accesos-fs3 p.101, accesos-fs3 p.102, accesos-fs3 p.103, accesos-fs3 p.104, accesos-fs3 p.105]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# ACL vs capacidades

Cualquier política de acceso se puede representar como una matriz sujeto-objeto, pero casi nunca se guarda entera. Las dos formas de almacenarla por filas o columnas son las listas de control de acceso y las capacidades.

## Tabla

| Mecanismo | Dónde guarda los permisos | Cómo verifica |
|---|---|---|
| Reglas implícitas | Se calculan "en el aire" según atributos | Evalúa las reglas en cada acceso |
| ACL | "almacena los permisos con los objetos del sistema", pares <S, P> | Comprueba si A está en P para el par <S, P> de la ACL del objeto |
| Capacidades | "Almacena los permisos con sujetos", pares <O, A> | El sujeto presenta una capacidad: "una capacidad es un tipo de 'boleto'" |

## Criterio de decisión

Lo que decide es dónde conviene guardar la información. "Almacenar la matriz explícitamente es costoso y usualmente innecesario". Unix/Linux, Mac OS y Windows "almacenan los permisos por medio de ACL". Con capacidades, "La posesión de una capacidad es de hecho una evidencia de permiso", así que no hace falta verificación, pero hay que impedir que se falsifiquen o alteren.

## Cuándo elegir cada uno

- ACL: cuando se quiere saber fácilmente quién accede a un objeto.
- Capacidades: cuando los sujetos deben poder delegar permisos "bajo circunstancias controladas".
- Reglas implícitas: cuando el sistema es grande, como en BLP.

## Relacionado

[[comparativas/mac-vs-dac]] · [[modelos/bell-lapadula]]

## Procedencia

- **Tabla** — accesos-fs3 p.101 · p.102 · p.103
- **Criterio de decisión** — accesos-fs3 p.104 · p.105
- **Cuándo elegir cada uno** — accesos-fs3 p.103 · incluye comentario del sistema
