---
id: aspectos-de-seguridad-informatica/comparativas/ataques-activos-pasivos-internos-externos
tipo: comparativa
tema: hacking-y-pentesting
fuentes: [hacking-pentest-clase p.7, hacking-pentest-clase p.8]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Ataques activos vs pasivos, internos vs externos

Los ataques se clasifican por dos ejes independientes: si cambian algo y de dónde vienen. Todos violan la tríada CIA (Confidencialidad, Integridad o Disponibilidad).

## Tabla

| Tipo | Rasgo | Ejemplo de la fuente |
|---|---|---|
| Activo | "Manipula o cambia los sistemas o la información" | Malware, Spear Phishing, Man-in-the-Middle |
| Pasivo | "Sin manipulación o cambio"; "Solo monitoreo" | Sniffing Wireless traffic |
| Interno | "Ejecutados desde dentro de la organización"; amenaza interna o intruso | Empleado o intruso dentro |
| Externo | Desde internet, socios en líneas rentadas o WiFi expuestas | Acceso por internet |

## Criterio de decisión

El eje activo/pasivo dice si el atacante deja huella al alterar el sistema; el interno/externo dice desde qué posición parte. Un ataque pasivo afecta sobre todo la confidencialidad, uno activo puede afectar las tres propiedades. Es una lectura del sistema sobre la tríada citada.

## Cuándo elegir cada uno

Es una clasificación, no una elección. Sirve para decidir qué prueba aplicar: un testeo interno revisa lo que podría hacer alguien con acceso (visita oficial, WiFi, VPN, Citrix, quiosco público) y uno externo parte desde afuera.

## Relacionado

[[definiciones/amenaza-vulnerabilidad-y-riesgo]] · [[modelos/fases-de-un-pentest]]

## Procedencia

- **Tabla** — hacking-pentest-clase p.7 · p.8
- **Criterio de decisión** — hacking-pentest-clase p.7 · incluye comentario del sistema
- **Cuándo elegir cada uno** — hacking-pentest-clase p.53 · incluye comentario del sistema
