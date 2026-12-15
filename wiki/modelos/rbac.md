---
id: aspectos-de-seguridad-informatica/modelos/rbac
tipo: modelo
tema: control-de-acceso
fuentes: [accesos-fs3 p.94, accesos-fs3 p.95, accesos-fs3 p.96, accesos-fs3 p.97, accesos-fs3 p.98, accesos-fs3 p.99]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo de control de acceso basado en roles (RBAC)

RBAC asocia permisos con roles y no con personas. Es el marco más usado en configuraciones comerciales porque refleja cómo se organizan las empresas.

## Qué modela

"RBAC asocia permisos con funciones / trabajos / roles dentro de una organización". Un rol es "una colección de funciones de trabajo", como presidente, gerente, cajero o auditor en un banco. Un individuo tiene roles autorizados y roles activos, y cada rol tiene transacciones asociadas, como "abrir una cuenta, cobrar un cheque, transferir fondos".

## Axiomas

Las tres reglas: Asignación de roles ("un sujeto puede ejecutar una transacción solo si el sujeto tiene un rol activo"), Autorización de roles ("el rol activo de un sujeto debe ser un rol autorizado") y Autorización de transacción. Un rol puede incluir a otro (subfunciones), y RBAC "también puede modelar la separación de funciones": si "cajero" está entre los roles de S, "auditor" no puede estarlo.

## Limitaciones

Es estático: "Una vez asignado un permiso o un rol a un usuario, cualquiera que obtenga las credenciales del usuario podría suplantarlo". Además sufre la "explosión de roles" cuando se necesitan condiciones finas, ver [[comparativas/rbac-vs-abac]].

## Críticas

Sus ventajas: "RBAC es fácil de administrar", los permisos son "apropiados para la organización" y permite "que un sujeto haga la transición entre roles sin tener que cambiar identidades".

## Relacionado

[[comparativas/rbac-vs-abac]] · [[modelos/clark-wilson]] · [[practicas/iam-con-minimo-privilegio-y-zero-trust]]

## Procedencia

- **Qué modela** — accesos-fs3 p.94 · p.95
- **Axiomas** — accesos-fs3 p.96 · p.97
- **Limitaciones** — accesos-fs3 p.106 · p.108
- **Críticas** — accesos-fs3 p.98 · p.99
