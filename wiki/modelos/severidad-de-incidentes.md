---
id: aspectos-de-seguridad-informatica/modelos/severidad-de-incidentes
tipo: modelo
tema: gestion-de-incidentes
fuentes: [incidentes-clase p.16, incidentes-clase p.17, incidentes-clase p.18]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo de clasificación y severidad de incidentes

Clasificar y asignar severidad convierte un incidente en una activación concreta de personas. El modelo cruza el tipo de incidente con un nivel de severidad que dice quién se involucra y en cuánto tiempo.

## Qué modela

Representa dos ejes. El primero es una taxonomía que conecta tipo con respuesta: Identidad ("Phishing, BEC, robo de sesión, MFA fatigue, cuenta privilegiada."), Malware ("Ransomware, loader, web shell, cryptominer, spyware."), Datos ("Exfiltración, exposición pública, pérdida, alteración, DLP.") y Disponibilidad y terceros ("DDoS, sabotaje, nube, proveedor, supply chain, OT."). El segundo es la severidad: "Severidad = impacto + alcance + urgencia + obligaciones".

## Axiomas

Los cuatro niveles de la fuente, con su activación: S1 Crítico ("Servicio esencial detenido, propagación o riesgo grave") activa "Equipo completo + crisis"; S2 Alto activa "CSIRT + negocio + Legal/DPO"; S3 Medio activa "Equipo técnico designado"; S4 Bajo sigue el "Proceso normal". Los objetivos iniciales van de "Inmediato; actualización ≤ 30 min" en S1 a "Registrar, corregir y cerrar" en S4.

## Limitaciones

La propia fuente aclara que es un "Ejemplo adaptable; no sustituye SLA ni requisitos sectoriales". Los umbrales de tiempo son orientativos y cada organización los fija con su regulación.

## Críticas

Una severidad fija ignora la evolución del incidente. Por eso el escalamiento tiene cuatro escalones, evento o alerta, incidente declarado, incidente mayor y crisis, y se sube cuando cambia el impacto.

## Relacionado

[[definiciones/evento-incidente-crisis]] · [[practicas/triage-primeros-15-minutos]] · [[frameworks/roles-e-incident-command]]

## Procedencia

- **Qué modela** — incidentes-clase p.16 · p.17
- **Axiomas** — incidentes-clase p.17
- **Limitaciones** — incidentes-clase p.17
- **Críticas** — incidentes-clase p.18 · incluye comentario del sistema
