---
id: aspectos-de-seguridad-informatica/modelos/origen-de-las-vulnerabilidades-en-el-sdlc
tipo: modelo
tema: desarrollo-seguro
fuentes: [devsecops-clase p.7, devsecops-clase p.8, devsecops-clase p.9, devsecops-clase p.10]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo del origen de las vulnerabilidades en el SDLC

Las vulnerabilidades no nacen todas en el código. El modelo las ubica por capa del ciclo de vida, y por eso los controles deben repartirse a lo largo de todo el flujo.

## Qué modela

Siete capas: Requisitos ("No se define qué proteger"), Diseño ("Confianza excesiva o mala autorización"), Código ("Inyección, XSS, errores, secretos"), Dependencias ("Librerías vulnerables o maliciosas"), API / Config ("Exposición, permisos, CORS, TLS"), Pipeline ("Secretos, runners, permisos excesivos") y Operación ("Falta de logs, alertas y respuesta"). Ejemplo: "si el backend no valida autorización, el frontend seguro no alcanza".

## Axiomas

Las etapas tempranas son donde más conviene prevenir: requisitos de seguridad (datos sensibles, roles, trazabilidad) y diseño seguro (límites de confianza, threat modelling con STRIDE, mínimo privilegio). Vulnerabilidades de código frecuentes: SQL y Command Injection, XSS, secretos hardcodeados, validación insuficiente, criptografía insegura, path traversal y deserialización insegura. Controles: codificación segura, revisión de código, consultas parametrizadas, validación server-side y SAST.

## Limitaciones

Tres superficies críticas: dependencias (typosquatting, dependency confusion, licencias), APIs (BOLA / IDOR, rate limiting ausente, tokens inseguros) y configuración (buckets públicos, debug habilitado, CORS permisivo, TLS débil). El modelo es un catálogo: no ordena por riesgo, tarea de [[definiciones/dread-y-priorizacion-de-amenazas]].

## Críticas

La lista mezcla tipos de fallas de naturaleza distinta, diseño y configuración, con distinta forma de detectarlas. Lo cubre la tabla de herramientas por etapa.

## Relacionado

[[comparativas/herramientas-de-seguridad-por-etapa]] · [[comparativas/vulnerabilidades-owasp-top-10]] · [[modelos/de-devops-a-devsecops]]

## Procedencia

- **Qué modela** — devsecops-clase p.7 · p.8
- **Axiomas** — devsecops-clase p.8 · p.9
- **Limitaciones** — devsecops-clase p.10 · incluye comentario del sistema
- **Críticas** — devsecops-clase p.16 · incluye comentario del sistema
