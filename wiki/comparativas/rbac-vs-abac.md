---
id: aspectos-de-seguridad-informatica/comparativas/rbac-vs-abac
tipo: comparativa
tema: control-de-acceso
fuentes: [accesos-fs3 p.107, accesos-fs3 p.108, accesos-fs3 p.109, accesos-fs3 p.110, accesos-fs3 p.111, accesos-fs3 p.112, accesos-fs3 p.113]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# RBAC vs ABAC

RBAC decide por el puesto y ABAC decide por el contexto. La clase propone usar ambos: RBAC como base y ABAC encima para las condiciones de seguridad.

## Tabla

| Característica | RBAC (Roles) | ABAC (Atributos) |
|---|---|---|
| Pregunta clave | ¿Qué puesto tienes? | ¿Qué características cumples hoy? |
| Flexibilidad | Baja (Rígido) | Muy Alta (Dinámico) |
| Administración | Simple | Compleja |
| Filosofía | Basado en la organización | Basado en el contexto |
| Componentes | "Usuario –> Rol –> Permisos" | Sujeto, Recurso, Acción y Entorno |
| Desventaja | "Explosión de roles" | "Más complejo de configurar inicialmente (requiere motores de reglas)" |

## Criterio de decisión

La diferencia práctica es la precisión: "En RBAC, el acceso es binario (Si/No). En ABAC, el acceso es contextual (Si, pero solo si cumples A, B y C)". Si el contador debe trabajar desde casa, en RBAC hay que crear un rol nuevo y en ABAC "solo añades la IP de su casa". Un robo de contraseña un domingo a las 3:00 AM desde otro país pasa con RBAC y se frena con ABAC. Y "El modelo ABAC es el único que permite aplicar Zero Trust".

## Cuándo elegir cada uno

La mejor práctica actual es "Usar RBAC para la base (agrupar gente por departamentos) y aplicar ABAC encima para poner las condiciones de seguridad (Zero Trust)". RBAC solo en organizaciones pequeñas o medianas; ABAC cuando se necesitan reglas finas sin crear miles de roles.

## Relacionado

[[modelos/rbac]] · [[modelos/zero-trust]] · [[practicas/iam-con-minimo-privilegio-y-zero-trust]]

## Procedencia

- **Tabla** — accesos-fs3 p.108 · p.109
- **Criterio de decisión** — accesos-fs3 p.111 · p.112 · p.113
- **Cuándo elegir cada uno** — accesos-fs3 p.108 · p.110
