---
id: aspectos-de-seguridad-informatica/practicas/comunicacion-y-evidencia-en-incidentes
tipo: practica
tema: gestion-de-incidentes
fuentes: [incidentes-clase p.27, incidentes-clase p.28]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Comunicación y evidencia durante un incidente

Dos cosas se pierden con facilidad bajo presión: el mensaje común y la prueba. La práctica fija reglas para comunicar con un solo canal y para preservar evidencia que después sirva técnica y legalmente.

## Qué es

"Toda comunicación necesita dueño, canal y cadencia". Durante el incidente: canal operativo seguro y alternativo, SITREP con "hechos, impacto, acciones, riesgos, decisiones y próximo hito", y vocero único para mensajes externos. La evidencia debe ser "íntegra, trazable y proporcional": Preservar ("Logs, memoria, discos, correo, nube, identidades, configuraciones y artefactos volátiles."), Documentar ("Quién, qué, cuándo, dónde, cómo, hash, herramientas, transferencias y decisiones.") y Proteger.

## Cuándo aplica

En todo incidente declarado. Las reglas de calidad de la fuente son: "Distinguir hecho, hipótesis y desconocido. No atribuir sin evidencia. No prometer fechas no validadas."

## Cuándo NO aplica

El nivel de evidencia es proporcional: en un incidente S4 de impacto mínimo no se justifica una adquisición forense completa. Es una lectura del criterio "proporcional" de la fuente.

## Antipatrón

Contener destruyendo la evidencia, o comunicar hipótesis como hechos. En exposición de datos la fuente pide "Cerrar acceso sin destruir evidencia".

## Relacionado

[[frameworks/roles-e-incident-command]] · [[definiciones/notificacion-de-brecha-en-uruguay]] · [[practicas/playbooks-ransomware-y-bec]]

## Procedencia

- **Qué es** — incidentes-clase p.27 · p.28
- **Cuándo aplica** — incidentes-clase p.27
- **Cuándo NO aplica** — incidentes-clase p.28 · incluye comentario del sistema
- **Antipatrón** — incidentes-clase p.45 · incluye comentario del sistema
