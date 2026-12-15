---
id: aspectos-de-seguridad-informatica/modelos/muralla-china
tipo: modelo
tema: control-de-acceso
fuentes: [accesos-fs3 p.87, accesos-fs3 p.88, accesos-fs3 p.89, accesos-fs3 p.90, accesos-fs3 p.91, accesos-fs3 p.92]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Política de la Muralla China

La Muralla China de Brewer y Nash resuelve un conflicto de interés muy concreto: que un consultor acceda a información de empresas competidoras. Es el ejemplo de que una política de seguridad puede diseñarse para un problema especializado.

## Qué modela

El caso: un abogado que asesora a American Airlines ¿podría violar la confidencialidad al consultar también para United Airlines? La política "es una política de confidencialidad de control de acceso y no es una política de integridad". Usa tres niveles de abstracción: objetos (archivos de una sola compañía), grupos de empresas y clases de conflicto, como "{ Ford, Chrysler, GM }".

## Axiomas

La regla simple: "Un sujeto puede acceder a información de cualquier empresa, siempre que ese sujeto nunca acceda a información de una empresa diferente en la misma clase de conflicto". Si se accede a un archivo de GM, "estará bloqueado para acceder a cualquier archivo de Ford o Chrysler". La propiedad *: la escritura solo se permite si el usuario "tiene acceso de lectura a objetos de esa empresa" y "NO tiene acceso de lectura a otras empresas en el mismo grupo de conflicto".

## Limitaciones

Los permisos "cambian dinámicamente": "Los derechos de acceso que cualquier sujeto disfruta dependen de la historia de los accesos anteriores". Eso la hace sensible al historial y más difícil de administrar que una política estática.

## Críticas

No es una política general: está "diseñada para abordar una preocupación muy específica". No resuelve integridad ni conflictos fuera de una clase de conflicto.

## Relacionado

[[modelos/bell-lapadula]] · [[modelos/clark-wilson]]

## Procedencia

- **Qué modela** — accesos-fs3 p.87 · p.88 · p.89
- **Axiomas** — accesos-fs3 p.90 · p.91
- **Limitaciones** — accesos-fs3 p.90 · p.92 · incluye comentario del sistema
- **Críticas** — accesos-fs3 p.92 · incluye comentario del sistema
