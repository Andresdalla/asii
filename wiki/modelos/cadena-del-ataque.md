---
id: aspectos-de-seguridad-informatica/modelos/cadena-del-ataque
tipo: modelo
tema: panorama-de-amenazas
fuentes: [situacion-actual-2026 p.62, situacion-actual-2026 p.63, situacion-actual-2026 p.64]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo de la cadena del ataque

Un ataque no es un único evento sino una secuencia de etapas. Eso importa en defensa, porque cortar un solo eslabón puede reducir mucho el impacto.

## Qué modela

La secuencia: "Reconocimiento Acceso inicial Ejecución Persistencia Movimiento lateral Exfiltración Impacto". La fuente dice "Un ataque es una cadena, no un único evento" y "Romper un eslabón puede reducir mucho el impacto." Los tipos frecuentes de ataque, malware, ransomware, phishing, spear phishing, fuerza bruta y explotación, caen en distintos eslabones.

## Axiomas

Cada eslabón tiene tres tipos de control. Preventivos: "MFA, hardening, parches, segmentación, privilegio mínimo." Detectivos: "Logs, EDR, SIEM, monitoreo de comportamiento, alertas." Respuesta: "Contención, erradicación, recuperación y lecciones aprendidas."

## Limitaciones

El modelo supone una secuencia lineal. Evasión y ocultación la complican: rootkits, túneles o "uso de protocolos legítimos para esconder actividad", que dificultan que un control detectivo vea el eslabón.

## Críticas

Sobre la IA: "La IA no reemplaza el método: acelera tareas, personaliza engaños y aumenta escala." La respuesta defensiva propuesta es "Más telemetría, mejores detecciones, validación de identidad y procesos diseñados para resistir engaños."

## Relacionado

[[modelos/modelo-completo-de-riesgo]] · [[practicas/reducir-el-roi-del-atacante]]

## Procedencia

- **Qué modela** — situacion-actual-2026 p.62 · p.63
- **Axiomas** — situacion-actual-2026 p.63
- **Limitaciones** — situacion-actual-2026 p.64 · incluye comentario del sistema
- **Críticas** — situacion-actual-2026 p.64
