---
id: aspectos-de-seguridad-informatica/practicas/iam-con-minimo-privilegio-y-zero-trust
tipo: practica
tema: control-de-acceso
fuentes: [accesos-fs3 p.14, accesos-fs3 p.119, accesos-fs3 p.120, accesos-fs3 p.121, accesos-fs3 p.123, accesos-fs3 p.124, accesos-fs3 p.125]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Esquema de IAM con mínimo privilegio y Zero Trust

Un esquema moderno de identidad y acceso funde RBAC y ABAC bajo Zero Trust. La clase lo arma en cuatro capas, de la identidad al ciclo de vida de los privilegios.

## Qué es

Antes de gestionar accesos hay que gestionar identidades: "Poder validar que el usuario que se conecta es quién dice ser", con MFA (token, rostro, iris, huella). El esquema tiene cuatro capas: Núcleo de identidad (identidades humanas con OIDC, identidades de máquinas con "certificados o tokens efímeros" y "MFA Adaptativo"), Control híbrido ("RBAC para la organización gruesa y ABAC para el ajuste fino"), Arquitectura Zero Trust (PAP, PDP y PEP) y Ciclo de vida y gobierno.

## Cuándo aplica

En todo entorno con nube, trabajo remoto o servicios internos. El resumen de la fuente: "El sistema verifica Identidad (MFA) + Rol (RBAC) + Contexto (ABAC)", se otorga acceso "al Recurso más pequeño posible" y "Se monitorea la sesión en tiempo real". Una política como código sería: permitir acceso al "Servidor_Pagos" si el rol es "Ingeniero_Soporte", el MFA está verificado y la ventana de mantenimiento está activa.

## Cuándo NO aplica

Para el caso de privilegios administrativos permanentes, el esquema los reemplaza: "Just-in-Time (JIT) Access" (por ejemplo, "2 horas para el mantenimiento") y "Just-Enough-Administration (JEA)".

## Antipatrón

Contraseñas estáticas en código ("hardcoded") entre máquinas, y privilegios elevados permanentes. La fuente exige "Auditoría Continua" para detectar anomalías.

## Relacionado

[[modelos/zero-trust]] · [[comparativas/rbac-vs-abac]] · [[definiciones/principio-de-minimo-privilegio]]

## Procedencia

- **Qué es** — accesos-fs3 p.14 · p.119 · p.120 · p.121
- **Cuándo aplica** — accesos-fs3 p.124 · p.125
- **Cuándo NO aplica** — accesos-fs3 p.123
- **Antipatrón** — accesos-fs3 p.120 · p.123
