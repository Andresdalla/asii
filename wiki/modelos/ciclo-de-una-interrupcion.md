---
id: aspectos-de-seguridad-informatica/modelos/ciclo-de-una-interrupcion
tipo: modelo
tema: continuidad-del-negocio
fuentes: [bcp-drp-clase p.4, bcp-drp-clase p.6]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo del ciclo de una interrupción

Toda interrupción recorre los mismos estados, y saber en cuál estás dice qué decisión toca. El modelo importa porque separa lo que se prepara antes, lo que se hace durante y lo que se vuelve a verificar después.

## Qué modela

Representa la vida de una disrupción como cuatro estados que se suceden: "Toda interrupción recorre cuatro estados". Detrás hay una idea más amplia: "La continuidad es una capacidad, no una carpeta", que se expresa en tres verbos, anticipar, responder y recuperar. La abstracción permite ubicar cada plan (BCP, DRP, crisis) en el estado que le corresponde.

## Axiomas

Los cuatro estados, tal como los describe la fuente, y lo que exige cada uno.

1. Normal: "Controles, redundancia, monitoreo y preparación."
2. Respuesta: "Proteger personas, declarar, estabilizar y entender."
3. Continuidad: "Operar a nivel mínimo aceptable con alternativas."
4. Recuperación: "Restaurar, reconciliar, retornar y aprender."

Los tres verbos del fundamento se alinean con ellos: anticipar es el estado Normal, responder cubre Respuesta y Continuidad, y recuperar es Recuperación.

## Limitaciones

El modelo es lineal y real no lo es: una recuperación puede volver a Respuesta si aparece un daño de datos. Tampoco dice cuánto dura cada estado; eso lo fijan el BIA y los objetivos de recuperación.

## Críticas

La fuente advierte que "El documento solo es evidencia de que estas decisiones fueron preparadas y probadas", es decir que el modelo no vale como papel sino como capacidad ensayada.

## Relacionado

[[comparativas/bcp-drp-incidentes-y-crisis]] · [[frameworks/iso-22301-y-marcos-de-continuidad]] · [[modelos/secuencia-de-recuperacion-drp]]

## Procedencia

- **Qué modela** — bcp-drp-clase p.4 · p.6 · incluye comentario del sistema
- **Axiomas** — bcp-drp-clase p.6 · incluye comentario del sistema
- **Limitaciones** — sin cita: comentario del sistema
- **Críticas** — bcp-drp-clase p.4
