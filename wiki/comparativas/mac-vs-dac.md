---
id: aspectos-de-seguridad-informatica/comparativas/mac-vs-dac
tipo: comparativa
tema: control-de-acceso
fuentes: [accesos-fs3 p.39, accesos-fs3 p.40]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Control de acceso obligatorio (MAC) vs discrecional (DAC)

Toda política de control de acceso es obligatoria o discrecional. La diferencia es si el dueño de un recurso puede cambiar las reglas.

## Tabla

| Tipo | Regla de aplicación | Ejemplo de la fuente |
|---|---|---|
| MAC | "Las reglas se aplican en cada intento de acceso, no a discreción de ningún sistema" | Bell-LaPadula: "no se permite el acceso a menos que se satisfagan la Propiedad de Seguridad Simple y la Propiedad *" |
| DAC | "La aplicación de la regla puede ser suspendida o modificada por algunos usuarios" | Unix: "la protección de archivos puede ser modificada por el propietario de un archivo" |

## Criterio de decisión

Lo que decide es quién controla la regla: el sistema (MAC) o los usuarios con permisos sobre el objeto (DAC). MAC se justifica cuando la confidencialidad es crítica y no puede depender de decisiones individuales; DAC es más flexible. La fuente nota que, en el mundo comercial, los controles suelen ser "discrecionales, de procedimientos, y descentralizados, en lugar de obligatorios y centralizados".

## Cuándo elegir cada uno

- MAC: entornos de seguridad multinivel, como el militar.
- DAC: entornos donde el dueño de los datos gestiona los accesos, como los permisos de archivos.

## Relacionado

[[modelos/bell-lapadula]] · [[comparativas/acl-vs-capacidades]]

## Procedencia

- **Tabla** — accesos-fs3 p.40
- **Criterio de decisión** — accesos-fs3 p.39 · p.49 · incluye comentario del sistema
- **Cuándo elegir cada uno** — sin cita: comentario del sistema
