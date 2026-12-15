---
id: aspectos-de-seguridad-informatica/comparativas/herramientas-de-seguridad-por-etapa
tipo: comparativa
tema: desarrollo-seguro
fuentes: [devsecops-clase p.16, devsecops-clase p.19]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Herramientas de seguridad por etapa del SDLC

Cada etapa del ciclo tiene herramientas y controles propios. La tabla de la clase sirve para decidir qué usar en cada momento y qué evidencia produce.

## Tabla

| Etapa | Herramientas / controles |
|---|---|
| Plan / Diseño | ASVS · STRIDE · DFD · Deciduous |
| Commit | Gitleaks · TruffleHog · Secret Scanning |
| Build | SAST: Checkmarx · Semgrep · SonarQube |
| Dependencias | SCA: Checkmarx SCA · Snyk · Dependabot |
| Contenedores / IaC | Trivy · Grype · Checkov · KICS · tfsec |
| Testing | DAST: ZAP · Burp · Checkmarx DAST |
| APIs | Postman · ZAP · 42Crunch · OWASP API Top 10 |
| Operación | SIEM · WAF · EDR · Logs · Alertas |

## Criterio de decisión

Lo que decide es qué se analiza: SAST mira el código fuente, SCA las dependencias, DAST la aplicación en ejecución, IaC scanning la configuración de infraestructura y secret scanning el repositorio. La matriz mínima de la clase vincula cada etapa con un riesgo, un control y una evidencia, por ejemplo código con SQL Injection se controla con "SAST / code review" y deja "Reporte y PR".

## Cuándo elegir cada uno

- SAST: durante el build, para fallas de código.
- SCA / SBOM: para dependencias vulnerables.
- DAST: en testing, contra la app corriendo.
- IaC scanning: antes del deploy, por ejemplo para un bucket público.
- SIEM / WAF: en operación, para ataques no detectados.

## Relacionado

[[practicas/security-gates-evidencias-y-metricas]] · [[modelos/origen-de-las-vulnerabilidades-en-el-sdlc]] · [[practicas/seguridad-del-pipeline-cicd]]

## Procedencia

- **Tabla** — devsecops-clase p.16
- **Criterio de decisión** — devsecops-clase p.19 · incluye comentario del sistema
- **Cuándo elegir cada uno** — devsecops-clase p.16 · p.19 · incluye comentario del sistema
