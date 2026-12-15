---
id: aspectos-de-seguridad-informatica/modelos/clark-wilson
tipo: modelo
tema: control-de-acceso
fuentes: [accesos-fs3 p.80, accesos-fs3 p.81, accesos-fs3 p.82, accesos-fs3 p.83, accesos-fs3 p.84, accesos-fs3 p.85]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo Clark-Wilson

Clark y Wilson (1987) sostuvieron que la integridad comercial merece su propio modelo, y lo construyeron alrededor de la coherencia del estado del sistema. Es una política de integridad para entornos comerciales como bancos.

## Qué modela

La preocupación primordial es "la coherencia entre los diversos componentes del estado del sistema". El ejemplo: "En un banco, los fondos al comienzo del día más los fondos depositados menos los fondos retirados deben ser iguales a los fondos al final del día". Las cuatro preocupaciones: Autenticación, Auditoría, "Transacciones bien definidas" y "Separación de tareas".

## Axiomas

Conceptos: CDI ("los objetos cuya integridad está protegida"), UDI (no validados), TP ("los únicos procedimientos permitidos para modificar los CDI") e IVP ("procedimientos destinados a verificar el mantenimiento de la integridad de los CDI"). Reglas de certificación, entre ellas "C2: Todos los TP deben certificarse como conservadores de la integridad", y de ejecución: "E1: Solo los TP certificados pueden manipular los CDI" y "E3: La identidad de cada usuario que intenta ejecutar un TP debe estar autenticada". Los permisos son tuplas "(user, TP, {conjunto CDI})".

## Limitaciones

La política "es bastante abstracta y debe ser instanciada con conjuntos de datos específicos (restringidos, y no restringidos), procedimientos de transformación, procedimientos de verificación, etc."

## Críticas

Frente a BLP y Biba, propone "un conjunto de mecanismos explícitamente diseñados" para consistencia, autenticación y auditoría. La separación de tareas está en la regla C3, que la lleva al nivel de asignación de TP a usuarios.

## Relacionado

[[modelos/lipner-matriz-de-integridad]] · [[modelos/biba]] · [[modelos/rbac]]

## Procedencia

- **Qué modela** — accesos-fs3 p.80 · p.81
- **Axiomas** — accesos-fs3 p.82 · p.83 · p.84
- **Limitaciones** — accesos-fs3 p.85
- **Críticas** — accesos-fs3 p.85 · p.83
