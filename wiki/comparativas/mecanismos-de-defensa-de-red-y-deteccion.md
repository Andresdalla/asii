---
id: aspectos-de-seguridad-informatica/comparativas/mecanismos-de-defensa-de-red-y-deteccion
tipo: comparativa
tema: fundamentos-de-seguridad
fuentes: [definiciones-fs1 p.35, definiciones-fs1 p.36, definiciones-fs1 p.37]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Router, firewall, proxy, IDS, IPS, EDR y XDR

Los mecanismos de defensa técnica se escalonan desde proteger los datos hasta detectar al atacante que ya entró. Cada uno cubre una capa distinta y ninguno alcanza solo.

## Tabla

| Mecanismo | Qué hace según la fuente |
|---|---|
| Router | "ACL para filtrar el acceso"; capa 3 del modelo OSI |
| Firewall | "Reglas de acceso"; capa 4 del modelo OSI |
| Proxy | "Agente autorizado para actuar en nombre de otro" |
| IDS | "Detecta patrones de tráfico, en base a firmas y reglas, y envía alertas al administrador" |
| IPS | "Detecta patrones de tráfico, en base a firmas y reglas, y toma decisiones sobre que hacer con el tráfico" |
| EDR | "Se centra en proteger dispositivos individuales (laptops, servidores)" |
| XDR | "evolución del EDR que unifica la seguridad en toda la infraestructura de la empresa (redes, nube, correos electrónicos e identidades)" |

## Criterio de decisión

Lo que ordena la tabla es el momento y el lugar del control. Router, firewall y proxy filtran el acceso desde Internet; IDS e IPS actúan "si ya ingresó en mi red"; EDR y XDR cubren los puntos finales y la infraestructura extendida. La diferencia entre IDS e IPS es que el primero avisa y el segundo decide.

## Cuándo elegir cada uno

Se combinan por capas. Para los datos, la clase lista protecciones por riesgo: lectura (criptografía), acceso (áreas asignadas), pérdida (respaldos) y contaminación (antivirus).

## Relacionado

[[practicas/linea-base-de-controles-operativos]] · [[practicas/triage-primeros-15-minutos]]

## Procedencia

- **Tabla** — definiciones-fs1 p.36 · p.37
- **Criterio de decisión** — definiciones-fs1 p.36 · p.37 · incluye comentario del sistema
- **Cuándo elegir cada uno** — definiciones-fs1 p.35 · incluye comentario del sistema
