---
id: aspectos-de-seguridad-informatica/modelos/fases-del-proceso-forense
tipo: modelo
tema: forense-digital
fuentes: [forense-fs5 p.15, forense-fs5 p.16, forense-fs5 p.17, forense-fs5 p.18, forense-fs5 p.46]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo de las fases del proceso forense

El proceso forense es una secuencia de seis fases que va de identificar la evidencia a presentarla. Cada fase protege la validez de las siguientes.

## Qué modela

Seis fases: Identificación, Recolección (con ensobrado y etiquetado), Preservación, Examinación, Análisis y Presentación o Reporte. Las técnicas principales son "Investigación Forense", "Duplicación Forense" y "Respuesta a incidente en vivo".

## Axiomas

Identificación: reconocer evidencia y contenedores, incluyendo pequeños dispositivos, almacenamiento no tradicional, "Evidencia volátil en la memoria", procesos en ejecución y puertos abiertos. Es clave "establecer el contexto y alcance" y "No operar como una aspiradora". Presentación: el investigador "seguramente deberá comparecer frente al tribunal como un testigo experto", y el desafío es "Presentar el material en términos simples, a los efectos de que el Juez o el CEO puedan entenderlo".

## Limitaciones

La secuencia no es estrictamente lineal en la práctica: en vivo, la evidencia volátil obliga a recolectar antes de preservar el resto. Además hay que evitar sobrevalorar las fuentes electrónicas: "No sobre evaluar fuentes de evidencia no electrónica", como manuales, papeles e impresiones.

## Críticas

Las fases son las de la clase y no un estándar. Detalles de cada una en [[practicas/recoleccion-e-imagen-forense]], [[practicas/cadena-de-custodia-e-integridad-por-hash]] y [[practicas/examinacion-y-analisis-de-evidencia]].

## Relacionado

[[definiciones/principios-forenses-y-las-tres-aes]] · [[practicas/analisis-forense-de-logs]]

## Procedencia

- **Qué modela** — forense-fs5 p.15 · p.16
- **Axiomas** — forense-fs5 p.17 · p.18 · p.46
- **Limitaciones** — forense-fs5 p.17 · p.18 · incluye comentario del sistema
- **Críticas** — sin cita: comentario del sistema
