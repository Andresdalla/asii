---
id: aspectos-de-seguridad-informatica/definiciones/privacidad-vs-seguridad
tipo: definicion
tema: fundamentos-de-seguridad
fuentes: [definiciones-fs1 p.46, definiciones-fs1 p.47]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Definición de privacidad y su relación con la seguridad

La privacidad necesita de la seguridad, pero no se reduce a ella. La clase la liga a la clasificación de la información y a dos modelos matemáticos que formalizan el riesgo de reidentificación.

## Enunciado

La privacidad "está vinculado con la clasificación que hacemos de la información, en diferentes clases dependiendo de la sensibilidad de cada dato". La fuente fija la relación: "Sin seguridad no hay privacidad, pero la privacidad no se reduce a la seguridad." Su riesgo tiene que ver con "Poder reidentificar a una persona en un conjunto de datos" y con poder asegurar que la participación de una persona en un conjunto de datos "es irrelevante para cualquier información agregada que podamos deducir de ellos".

## Ejemplo

K-anonimato es un "modelo matemático de privacidad diseñado para proteger la identidad de las personas al compartir conjuntos de datos". Differential Privacy, de Cynthia Dwork, es un "marco matemático y estadístico que permite a las organizaciones analizar grandes conjuntos de datos (Big Data) extrayendo información valiosa y precisa, sin comprometer la identidad".

## Contraejemplo

Un sistema muy seguro puede violar la privacidad: si libera un conjunto de datos donde cada fila se puede reidentificar, el control de acceso funciona y la privacidad igual se pierde. Es una lectura del sistema.

## Confusiones frecuentes

Se confunde con confidencialidad. La confidencialidad restringe quién accede; la privacidad incluye qué se puede deducir de datos que ya se publicaron. La norma local es la Ley 18.331, ver [[definiciones/principios-de-la-ley-18331]].

## Relacionado

[[definiciones/cia-y-aspectos-de-seguridad]] · [[definiciones/principios-de-la-ley-18331]] · [[definiciones/gdpr]]

## Procedencia

- **Enunciado** — definiciones-fs1 p.46 · p.47
- **Ejemplo** — definiciones-fs1 p.47
- **Contraejemplo** — sin cita: comentario del sistema
- **Confusiones frecuentes** — definiciones-fs1 p.46 · incluye comentario del sistema
