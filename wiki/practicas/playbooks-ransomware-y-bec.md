---
id: aspectos-de-seguridad-informatica/practicas/playbooks-ransomware-y-bec
tipo: practica
tema: gestion-de-incidentes
fuentes: [incidentes-clase p.41, incidentes-clase p.42, incidentes-clase p.43, incidentes-clase p.44, incidentes-clase p.45, incidentes-clase p.46]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Playbooks de ransomware, BEC, fuga de datos y nube

Un playbook baja un escenario a decisiones y acciones concretas. La clase detalla los cinco escenarios que conviene tener primero y muestra cómo se ve un playbook por dentro.

## Qué es

Un playbook tiene disparadores, objetivos, roles, decisiones, acciones, recuperación, datos y cierre. Para ransomware, "la primera hora protege la recuperación": 0–15 min "Declarar y frenar propagación", 15–30 "Entender alcance", 30–45 "Proteger lo crítico" y 45–60 "Fijar estrategia". Para phishing/BEC, el foco es "contener la identidad y el proceso de fraude": revocar sesiones y tokens, preservar, determinar alcance y detener el fraude contactando bancos "por canal conocido". Fuga de datos y nube piden "preservar alcance y control".

## Cuándo aplica

Para los primeros cinco por riesgo y repetición: phishing/BEC/identidad, ransomware y extorsión, exposición o fuga de datos, compromiso de nube o claves, y proveedor o supply chain. Se priorizan por probabilidad, impacto, velocidad de propagación, complejidad y frecuencia.

## Cuándo NO aplica

Un playbook no cubre lo que no se previó: la fuente dice "Adaptar a OT, DDoS, insider o fraude". Y la automatización de runbooks tiene condiciones: "Automatice solo lo verificable y reversible".

## Antipatrón

Aislar sin criterio. El playbook de ransomware pide "Aislar con criterio", y el tabletop muestra el dilema de operaciones que pide no aislar el ERP porque cierra facturación.

## Relacionado

[[comparativas/politica-plan-playbook-y-runbook]] · [[practicas/triage-primeros-15-minutos]] · [[practicas/tabletop-y-metricas-de-incidentes]]

## Procedencia

- **Qué es** — incidentes-clase p.41 · p.43 · p.44 · p.45
- **Cuándo aplica** — incidentes-clase p.42
- **Cuándo NO aplica** — incidentes-clase p.42 · p.46
- **Antipatrón** — incidentes-clase p.43 · p.47
