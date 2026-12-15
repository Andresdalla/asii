---
id: aspectos-de-seguridad-informatica/modelos/lipner-matriz-de-integridad
tipo: modelo
tema: control-de-acceso
fuentes: [accesos-fs3 p.50, accesos-fs3 p.72, accesos-fs3 p.73, accesos-fs3 p.74, accesos-fs3 p.75, accesos-fs3 p.76, accesos-fs3 p.77, accesos-fs3 p.78]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo de matriz de integridad de Lipner

Lipner combinó BLP y Biba para modelar las restricciones de integridad de un entorno comercial. El resultado muestra tanto que se puede como que no es del todo natural.

## Qué modela

Cinco preocupaciones de un entorno de datos comercial, entre ellas que "Los usuarios no deberían escribir sus propios programas", que se desarrolle y pruebe en un entorno de pruebas y que mover aplicaciones a producción "requiera de un proceso especial", controlado y auditado. El modelo usa dos niveles de confidencialidad (Audit Manager y System Low) con categorías Production, Development y System Development, y tres clasificaciones de integridad (System Program, Operational y System Low) con categorías Production y Development.

## Axiomas

Los niveles se asignan "basado en sus roles en la organización y sus necesidades de saber". Un usuario común tiene (SL, {SP}) y (ISL, {IP}); un controlador del sistema tiene el permiso de degradación, es decir "la capacidad de mover software (objetos) desde desarrollo a producción".

## Limitaciones

Mover objetos del desarrollo a producción "significa cambiar sus etiquetas. No hay una manera obvia de hacer eso en BLP o en BIBA", así que se requirieron "modificaciones relacionadas con la tranquilidad". La clase concluye: "El resultado es aceptable, pero no del todo intuitivo".

## Críticas

A Lipner "sólo le interesaba establecer los entornos de Desarrollo y de Producción, y que los mismos estuvieran separados". La alternativa propuesta fue un modelo propio para integridad comercial: [[modelos/clark-wilson]].

## Relacionado

[[modelos/biba]] · [[modelos/bell-lapadula]] · [[modelos/clark-wilson]]

## Procedencia

- **Qué modela** — accesos-fs3 p.50 · p.72 · p.73 · p.74
- **Axiomas** — accesos-fs3 p.75 · p.76
- **Limitaciones** — accesos-fs3 p.77 · p.78
- **Críticas** — accesos-fs3 p.78 · p.80
