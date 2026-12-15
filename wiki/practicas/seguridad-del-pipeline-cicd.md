---
id: aspectos-de-seguridad-informatica/practicas/seguridad-del-pipeline-cicd
tipo: practica
tema: desarrollo-seguro
fuentes: [devsecops-clase p.11]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Seguridad del pipeline CI/CD

El pipeline también es superficie de ataque: quien lo compromete llega a producción con la firma del equipo. La práctica lo protege como a cualquier otro sistema crítico.

## Qué es

"CI/CD requiere controles de seguridad propios" a lo largo del recorrido Repo, Pull Request, CI, Runner, Build, Artifact y Deploy. Los controles: "protección de ramas, revisión obligatoria, secret scanning, mínimos privilegios, firma de artefactos y segregación de ambientes".

## Cuándo aplica

Siempre que haya integración o entrega continua. Los riesgos que cubre son "Secretos en variables o logs", "Runners comprometidos", "Permisos excesivos en CI/CD", "Ramas sin protección", "Artefactos no firmados" y "Scripts inseguros".

## Cuándo NO aplica

No sustituye el análisis del código ni de las dependencias: protege el camino por el que el software se construye y se despliega, no su contenido. Lectura del sistema.

## Antipatrón

Dejar secretos en el repositorio o en variables visibles en logs, y permitir que cualquiera publique en la rama principal sin revisión. Las herramientas para detectar secretos están en [[comparativas/herramientas-de-seguridad-por-etapa]].

## Relacionado

[[modelos/de-devops-a-devsecops]] · [[practicas/security-gates-evidencias-y-metricas]] · [[definiciones/principio-de-minimo-privilegio]]

## Procedencia

- **Qué es** — devsecops-clase p.11
- **Cuándo aplica** — devsecops-clase p.11
- **Cuándo NO aplica** — sin cita: comentario del sistema
- **Antipatrón** — devsecops-clase p.11 · incluye comentario del sistema
