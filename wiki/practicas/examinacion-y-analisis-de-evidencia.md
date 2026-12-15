---
id: aspectos-de-seguridad-informatica/practicas/examinacion-y-analisis-de-evidencia
tipo: practica
tema: forense-digital
fuentes: [forense-fs5 p.34, forense-fs5 p.35, forense-fs5 p.36, forense-fs5 p.37, forense-fs5 p.38, forense-fs5 p.39, forense-fs5 p.40, forense-fs5 p.41, forense-fs5 p.42, forense-fs5 p.43, forense-fs5 p.44, forense-fs5 p.45]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Examinación y análisis de la evidencia

Con la imagen autenticada, la examinación mira qué hay y el análisis responde qué pasó. Los métodos dependen del objetivo de la investigación.

## Qué es

Examinación: ver el sistema de archivos, "Recuperar archivos y carpetas borradas", determinar palabras clave, línea de tiempo y zona horaria, y revisar la metadata (usuarios, permisos, marcas de tiempo). Se busca "Buscar primero por lo obvio". Análisis según objetivo: "Localizar el daño material", "Reconstruir el evento", "Determinar en nivel de compromiso del sistema" y "Analizar la autoría del ataque". La reconstrucción usa logs, timestamps e información de firewall o IDS.

## Cuándo aplica

En sistemas comprometidos conviene "comparar contra estados conocidos" (Tripwire, bases de archivos correctos), buscar MACs inusuales, conexiones abiertas o en escucha y archivos en ubicaciones no comunes. Los ejecutables desconocidos se corren en un entorno controlado: sistema dedicado, sandbox o máquina virtual. La autoría: "por lo menos determinar el nivel de habilidades del autor puede ser importante".

## Cuándo NO aplica

El tiempo tiene límites: "No se pueden ordenar eventos que ocurren en el mismo intervalo de tiempo", los relojes de múltiples sistemas tienen "deriva" y los cabezales de correo traen zonas horarias. A veces "solo se dispone de la última MAC".

## Antipatrón

Subestimar el volumen: "La aguja en el pajar", con almacenamiento de terabytes y "Potencialmente millones de archivos". Y no mirar la ofuscación: extensión, nombre o ubicación modificados, y datos "encriptados, ocultos u ofuscados".

## Relacionado

[[practicas/analisis-forense-de-logs]] · [[modelos/fases-del-proceso-forense]] · [[practicas/recoleccion-e-imagen-forense]]

## Procedencia

- **Qué es** — forense-fs5 p.34 · p.35 · p.36 · p.37 · p.40
- **Cuándo aplica** — forense-fs5 p.43 · p.44 · p.45
- **Cuándo NO aplica** — forense-fs5 p.41 · p.42
- **Antipatrón** — forense-fs5 p.39 · p.42
