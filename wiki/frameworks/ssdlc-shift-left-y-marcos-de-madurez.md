---
id: aspectos-de-seguridad-informatica/frameworks/ssdlc-shift-left-y-marcos-de-madurez
tipo: framework
tema: desarrollo-seguro
fuentes: [devsecops-clase p.12, devsecops-clase p.13, devsecops-clase p.14, devsecops-clase p.15]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Framework SSDLC, Shift Left y marcos de madurez

Las metodologías de desarrollo seguro responden tres preguntas: en qué momento se hace cada actividad, dónde se aprende de lo que pasa y cómo se mide la madurez. Se combinan, no compiten.

## Roles

SSDLC (Secure Software Development Life Cycle) recorre Requisitos (ASVS, clasificación, criterios), Diseño (threat model, STRIDE, DFD), Desarrollo (code review, SAST, secretos), Testing (DAST, API testing, casos negativos) y Operación (logs, monitoreo, respuesta). Marcos complementarios: OWASP SAMM ("Modelo de madurez" con cinco funciones: Governance, Design, Implementation, Verification, Operations), OWASP ASVS ("Checklist técnico de seguridad") y Microsoft SDL.

## Artefactos

Shift Left es "Encontrar problemas antes: requisitos, diseño, código, dependencias y pipeline". Shift Right es "Monitorear producción, detectar abuso, aprender de incidentes y ajustar controles". El modelado de amenazas se ordena en cuatro preguntas: "¿Qué estamos construyendo? ¿Qué puede salir mal? ¿Qué controles aplicamos? ¿Cómo sabemos que funcionó?".

## Ceremonias

SAMM "Define hoja de ruta por niveles". ASVS es "Muy útil para requisitos y pruebas" y cubre autenticación, sesiones, acceso, APIs, logging y criptografía. Microsoft SDL va de requisitos y threat modelling a revisión final y respuesta ante vulnerabilidades.

## Críticas

Solo Shift Left deja a ciegas la producción, y solo Shift Right llega tarde. Por eso la clase los une: "Prevenir temprano y aprender desde producción".

## Relacionado

[[modelos/de-devops-a-devsecops]] · [[practicas/modelado-de-amenazas]] · [[practicas/aseguramiento-y-madurez]]

## Procedencia

- **Roles** — devsecops-clase p.12 · p.15
- **Artefactos** — devsecops-clase p.13 · p.14
- **Ceremonias** — devsecops-clase p.15
- **Críticas** — devsecops-clase p.13 · incluye comentario del sistema
