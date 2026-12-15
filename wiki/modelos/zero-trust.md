---
id: aspectos-de-seguridad-informatica/modelos/zero-trust
tipo: modelo
tema: control-de-acceso
fuentes: [accesos-fs3 p.114, accesos-fs3 p.115, accesos-fs3 p.116, accesos-fs3 p.117, accesos-fs3 p.122]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo Zero Trust

Zero Trust abandona la idea de que lo que está dentro de la red es confiable. Es la respuesta al trabajo remoto, la nube y el ransomware, que volvieron "obsoletos los perímetros de red tradicionales".

## Qué modela

"Un enfoque estratégico de ciberseguridad que elimina la confianza implícita en cualquier usuario, dispositivo o sistema, sin importar si se encuentra dentro o fuera del perímetro de la red". Se opone al modelo de "Castillo y Foso" y opera bajo el principio de "nunca confiar, siempre verificar".

## Axiomas

Tres principios: Verificación Continua ("Cada solicitud de acceso se autentica, autoriza y cifra"), Privilegio Mínimo ("limitando el movimiento lateral de posibles atacantes") y Asumir la Brecha, con microsegmentación. Seis pilares: Identidad, Dispositivos, Aplicaciones, Datos, Infraestructura y Redes. La arquitectura, inspirada en NIST SP 800-207, tiene PAP (donde se crean reglas), PDP (el "cerebro" que evalúa) y PEP (el "guardián" que bloquea o permite).

## Limitaciones

Exige verificar contexto en cada solicitud, por lo que depende de ABAC y de motores de reglas. No es un producto: es un enfoque, y su implementación abarca los seis pilares.

## Críticas

El estándar es de NIST: "Organizaciones como el NIST han estandarizado estas prácticas para ayudar a las empresas a modernizar su seguridad".

## Relacionado

[[comparativas/rbac-vs-abac]] · [[practicas/iam-con-minimo-privilegio-y-zero-trust]] · [[definiciones/principio-de-minimo-privilegio]]

## Procedencia

- **Qué modela** — accesos-fs3 p.114
- **Axiomas** — accesos-fs3 p.115 · p.116 · p.122
- **Limitaciones** — accesos-fs3 p.113 · incluye comentario del sistema
- **Críticas** — accesos-fs3 p.117
