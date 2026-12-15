---
id: aspectos-de-seguridad-informatica/definiciones/cia-y-aspectos-de-seguridad
tipo: definicion
tema: fundamentos-de-seguridad
fuentes: [definiciones-fs1 p.32, definiciones-fs1 p.40, definiciones-fs1 p.42, definiciones-fs1 p.43, definiciones-fs1 p.44, definiciones-fs1 p.45, definiciones-fs1 p.49]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Definición de confidencialidad, integridad, disponibilidad y aspectos asociados

Gran parte de la seguridad informática consiste en proteger tres propiedades de los datos, y dos más según el contexto. Esta definición es la base de casi todos los demás módulos.

## Enunciado

Confidencialidad: "La información solo debe ser accesible por personas, sistemas o entidades autorizadas." Integridad: "Los datos deben ser exactos y completos, protegiéndolos contra alteraciones, modificación o eliminaciones no autorizadas." Disponibilidad: "Los sistemas y la información deben estar accesibles y utilizables cuando los usuarios autorizados los necesiten." Se agregan Autenticación ("¿Cómo establecemos la identidad del usuario?") y No Repudio ("¿Puede el usuario negar sus acciones?").

## Ejemplo

Cuál pesa más depende del contexto: "Para el Ministerio de Defensa, proteger la CONFIDENCIALIDAD del plan nacional de seguridad es de vital importancia", para un banco "proteger la INTEGRIDAD de las cuentas habla de credibilidad", y para una tienda en línea "proteger la DISPONIBILIDAD es un tema de supervivencia".

## Contraejemplo

Una denegación de servicio no viola la confidencialidad ni la integridad: ataca la disponibilidad. La fuente observa que "Muchos ataques de virus y de gusanos son ataques de Denegación de Servicios", con el caso de MyDoom y un impacto estimado de U$S 38.500 millones.

## Confusiones frecuentes

Integridad "es un concepto más confuso que la Confidencialidad, y depende mucho más en el contexto". Autorización y autenticación se confunden: la primera pregunta qué permisos tiene el usuario, la segunda quién es. Los mismos pilares aparecen en [[definiciones/normativas-y-pilares-de-seguridad]].

## Relacionado

[[definiciones/normativas-y-pilares-de-seguridad]] · [[definiciones/privacidad-vs-seguridad]] · [[modelos/firma-digital]]

## Procedencia

- **Enunciado** — definiciones-fs1 p.32 · p.40
- **Ejemplo** — definiciones-fs1 p.42
- **Contraejemplo** — definiciones-fs1 p.45 · p.48
- **Confusiones frecuentes** — definiciones-fs1 p.44 · p.6 · incluye comentario del sistema
