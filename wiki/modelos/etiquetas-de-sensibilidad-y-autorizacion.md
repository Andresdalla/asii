---
id: aspectos-de-seguridad-informatica/modelos/etiquetas-de-sensibilidad-y-autorizacion
tipo: modelo
tema: control-de-acceso
fuentes: [accesos-fs3 p.18, accesos-fs3 p.19, accesos-fs3 p.20, accesos-fs3 p.21, accesos-fs3 p.22, accesos-fs3 p.24, accesos-fs3 p.27]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo de etiquetas de sensibilidad y niveles de autorización

Para controlar quién lee qué en un entorno con información de distinta sensibilidad, hay que etiquetar tanto a los documentos como a las personas. Es el problema que la clase llama seguridad de múltiples niveles (MLS) y la base de los modelos de confidencialidad.

## Qué modela

La información se separa "en contenedores independientes" (documentos, carpetas, objetos, archivos) "etiquetados de acuerdo con su propio nivel de sensibilidad". La etiqueta tiene "un componente jerárquico (Nivel)" y "un conjunto de categorías de necesidad de saber (Categorias)". Los niveles forman un orden lineal, por ejemplo "Sin clasificar (público) / Confidencial / Secreto / Súper-Secreto"; las categorías son un conjunto desordenado, como Criptografía o Nuclear.

## Axiomas

Las personas llevan una etiqueta de nivel de autorización con la misma forma: "las etiquetas en los documentos indican la sensibilidad de la información contenida" y "las etiquetas en las personas indican el nivel de autorización de acceso". Un documento con información mezclada toma "el nivel de sensibilidad más alto" y "todas las categorías de información incluidas". Las categorías de necesidad de saber son una instancia del Principio del Mínimo Privilegio: [[definiciones/principio-de-minimo-privilegio]].

## Limitaciones

La clasificación es un trabajo previo: "Alguien en la organización tomó estas decisiones de etiquetado. Los criterios de cómo fue hecho están fuera del alcance de nuestro curso." Además, un documento puede ser degradado o actualizado: la clasificación "debe ser cambiada".

## Críticas

El ejemplo de acceso muestra que la comparación no es solo de nivel: con autorización (Secreto: {Criptografía, Nuclear}) y sensibilidad (Súper Seguro: {Criptografía}) la respuesta es "No", aunque tenga más categorías, porque el nivel es menor. Las reglas formales están en [[definiciones/relacion-dominante]].

## Relacionado

[[definiciones/relacion-dominante]] · [[modelos/bell-lapadula]] · [[definiciones/principio-de-minimo-privilegio]]

## Procedencia

- **Qué modela** — accesos-fs3 p.18 · p.19 · p.20
- **Axiomas** — accesos-fs3 p.22 · p.24 · p.25
- **Limitaciones** — accesos-fs3 p.21 · p.22
- **Críticas** — accesos-fs3 p.27
