---
id: aspectos-de-seguridad-informatica/practicas/analisis-forense-de-logs
tipo: practica
tema: forense-digital
fuentes: [forense-fs5 p.48, forense-fs5 p.49, forense-fs5 p.51, forense-fs5 p.52]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Análisis forense de logs

Los registros de eventos son una de las fuentes de evidencia más críticas para reconstruir qué pasó y quién fue el responsable. La práctica los recolecta, los normaliza y arma una línea de tiempo.

## Qué es

La revisión de logs "es el proceso de recopilar, preservar y analizar los registros de eventos de un sistema para detectar incidentes de seguridad, identificar intrusiones y reconstruir líneas de tiempo". Fases: Recopilación y Preservación ("el paso más crítico", con clonación bit a bit o bloqueadores físicos y verificación de hash), Normalización y Correlación (estandarizar fechas, horas e IPs de varias fuentes) y Construcción de líneas de tiempo.

## Cuándo aplica

Con fuentes por sistema operativo. En Windows: Event Logs (.evtx), artefactos del Registro (SAM, Security, Software, System) y la MFT. En Linux: "/var/log/auth.log", "/var/log/syslog o /var/log/messages" y los logs de servidores web. Herramientas: KAPE para recolectar, Plaso (Log2Timeline) para líneas de tiempo y SIEM para correlación en tiempo real.

## Cuándo NO aplica

Los logs insuficientes limitan la reconstrucción: "Insuficiente información en los archivos de registro (Logs)". Y no sirve si el reloj no está sincronizado, ver el problema del tiempo en [[practicas/examinacion-y-analisis-de-evidencia]].

## Antipatrón

Analizar los logs originales sin preservarlos ni calcular hash. La fuente exige "Calcular y verificar los valores hash" para garantizar que los datos no se modificaron.

## Relacionado

[[practicas/examinacion-y-analisis-de-evidencia]] · [[practicas/cadena-de-custodia-e-integridad-por-hash]] · [[practicas/linea-base-de-controles-operativos]]

## Procedencia

- **Qué es** — forense-fs5 p.48 · p.49
- **Cuándo aplica** — forense-fs5 p.51 · p.52
- **Cuándo NO aplica** — forense-fs5 p.42 · incluye comentario del sistema
- **Antipatrón** — forense-fs5 p.49 · incluye comentario del sistema
