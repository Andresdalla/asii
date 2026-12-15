---
id: aspectos-de-seguridad-informatica/comparativas/vulnerabilidades-owasp-top-10
tipo: comparativa
tema: desarrollo-seguro
fuentes: [devsecops-clase p.72, devsecops-clase p.91, devsecops-clase p.98, devsecops-clase p.109, devsecops-clase p.110, devsecops-clase p.111, devsecops-clase p.115, devsecops-clase p.116, devsecops-clase p.117, devsecops-clase p.118]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Categorías de vulnerabilidades OWASP y su prevención principal

La clase recorre las categorías del OWASP Top 10 con una medida principal de prevención para cada una. Las demostraciones usan la aplicación de práctica OWASP Juice Shop.

## Tabla

| Categoría | Qué es | Medida principal de prevención |
|---|---|---|
| Broken Access Control | "Amplia y sencilla plataforma de ataque": leer o modificar datos, exfiltrar, disrupción | "Least privileges and Deny by default" |
| Cryptographic Failure | "Algoritmos y keys débiles, implementación incorrecta de criptografía" | "Utilizar algoritmos criptográficos robustos y seguros" |
| Injections | Afectan confidencialidad, integridad y disponibilidad | "Validación y sanitización" |
| Insecure Design | Susceptibilidad en validación, autenticación, protocolos y sesiones | "DevSecOps" |
| Security Misconfiguration | "Difícil de detectar y arreglar" | "Hardening" |
| Vulnerable and Outdated Components | "Aumento de riesgo, vulnerabilidades dinámicas" | "Planned updates y SCA" |
| Identification and Authentication Flaws | Combinaciones por defecto, listados filtrados y fuerza bruta | "MFA y chequeo de default credentials" |
| Software and Data Integrity Failures | "Ausencia de chequeos de integridad en actualizaciones y supply chain" | "digital signatures o hostear repositorios" |
| Security Logging and Monitoring Failure | "Poca capacidad de detección y respuesta" | "Utilizar herramientas de detección y habilitar logs de sistema" |
| SSRF | Permite enumeración de la red y movimiento lateral | "Deny by default, whitelist y validación" |

## Criterio de decisión

Cada categoría se relaciona con una etapa del SDLC y con un control de [[comparativas/herramientas-de-seguridad-por-etapa]]. Las demostraciones ilustran el concepto: una inyección SQL por un formulario de login que arma la consulta con texto del usuario, una validación débil de rutas, tokens JWT con contenido legible, cupones de descuento con una codificación reversible y una librería de autenticación desactualizada con una omisión de autorización conocida.

## Cuándo elegir cada uno

No se elige: se cubren todas. La prioridad la da el riesgo ([[definiciones/dread-y-priorizacion-de-amenazas]]). Sobre SSRF ver [[definiciones/ssrf]].

## Relacionado

[[definiciones/ssrf]] · [[definiciones/cve-cwe-cvss-y-epss]] · [[modelos/origen-de-las-vulnerabilidades-en-el-sdlc]]

## Procedencia

- **Tabla** — devsecops-clase p.72 · p.91 · p.98 · p.109 · p.110 · p.111 · p.115 · p.116 · p.117 · p.118
- **Criterio de decisión** — devsecops-clase p.79 · p.96 · p.99 · p.101 · p.112 · incluye comentario del sistema
- **Cuándo elegir cada uno** — sin cita: comentario del sistema
