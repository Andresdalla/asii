---
id: aspectos-de-seguridad-informatica/modelos/de-devops-a-devsecops
tipo: modelo
tema: desarrollo-seguro
fuentes: [devsecops-clase p.3, devsecops-clase p.4, devsecops-clase p.5, devsecops-clase p.6, devsecops-clase p.20]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo de DevOps a DevSecOps

DevOps acelera la entrega, y sin seguridad integrada también acelera la llegada de vulnerabilidades a producción. DevSecOps incorpora la seguridad al mismo flujo en lugar de agregarla al final.

## Qué modela

DevOps es "Una forma de trabajo para entregar software rápido, confiable y automatizado", con ciclo "Plan Code Build Test Release Deploy Operate Monitor". La idea central: "La vulnerabilidad se introduce antes de que el atacante la explote". El ataque ocurre al final, "pero la vulnerabilidad muchas veces se creó al principio". El objetivo de DevSecOps es "detectar, prevenir y gestionar estos problemas dentro del flujo normal de trabajo".

## Axiomas

DevOps aporta velocidad, automatización, calidad operativa y monitoreo técnico; DevSecOps suma seguridad desde el diseño, pruebas automatizadas, gestión de riesgos y monitoreo de amenazas. La responsabilidad es compartida entre Desarrollo, Operaciones, Seguridad y Negocio. La clase lo cierra: "Desarrollo seguro no significa desarrollar más lento. Significa desarrollar con menos incidentes, menos retrabajo y más confianza."

## Limitaciones

El modelo supone automatización madura: "La seguridad debe estar automatizada y evidenciada". Sin herramientas en el pipeline, la responsabilidad compartida queda en declaración.

## Críticas

Antes de DevOps había "Equipos separados", "Despliegues manuales" y "Ambientes inconsistentes". El riesgo de la alternativa es que la seguridad sea otro equipo separado.

## Relacionado

[[frameworks/ssdlc-shift-left-y-marcos-de-madurez]] · [[practicas/seguridad-del-pipeline-cicd]] · [[practicas/security-gates-evidencias-y-metricas]]

## Procedencia

- **Qué modela** — devsecops-clase p.3 · p.4 · p.5
- **Axiomas** — devsecops-clase p.6 · p.20
- **Limitaciones** — devsecops-clase p.20 · incluye comentario del sistema
- **Críticas** — devsecops-clase p.4 · incluye comentario del sistema
