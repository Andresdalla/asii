---
id: aspectos-de-seguridad-informatica/frameworks/pci-dss
tipo: framework
tema: normativa-y-regulacion
fuentes: [normativas-fs2 p.63, normativas-fs2 p.64, normativas-fs2 p.65, normativas-fs2 p.66, normativas-fs2 p.67, normativas-fs2 p.68, normativas-fs2 p.69, normativas-fs2 p.70, normativas-fs2 p.71]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Framework PCI DSS

PCI DSS es el estándar de seguridad de datos para la industria de tarjetas de pago. A diferencia de ISO 27001 o NIST, es obligatorio para quien maneja datos de tarjetas, y detalla controles concretos.

## Roles

"Es obligatorio para cualquier organización que procese, almacene o transmita datos de tarjetas". Lo establece el PCI SCC, integrado por VISA, Mastercard, American Express, Discover y JCB, y su propósito es "prevenir el fraude y garantizar un entorno de transacciones seguro". La versión actual es la 4.0.1.

## Artefactos

Seis objetivos de control desglosados en 12 requisitos: red segura (1 controles de red, 2 configuraciones seguras), proteger datos del titular (3 datos almacenados, 4 datos cifrados en tránsito), gestión de vulnerabilidades (5 malware, 6 desarrollo seguro), control de acceso (7 mínimo privilegio, 8 identificación y MFA, 9 acceso físico), supervisión (10 logs, 11 pruebas) y política (12).

## Ceremonias

Plazos y periodicidades concretas: revisión de reglas de red "cada 6 meses", parches críticos "en un plazo máximo de 30 días", logs revisados "diariamente" y guardados "durante un período mínimo de 1 año", escaneos "cada trimestre" y pentest "al menos una vez al año".

## Críticas

La prohibición central: "Nunca se deben almacenar los datos confidenciales de autenticación (CAV2/CVC2/CVV2, PIN o datos de la banda magnética/chip) después de la autorización del pago". En la 4.0, "el uso de MFA es obligatorio para todo acceso al entorno CDE, no solo para administradores o conexiones remotas".

## Relacionado

[[comparativas/niveles-de-cumplimiento-pci-dss]] · [[frameworks/cis-controls-v8-1]] · [[frameworks/iso-27001-y-sgsi]]

## Procedencia

- **Roles** — normativas-fs2 p.63 · p.64
- **Artefactos** — normativas-fs2 p.65 · p.66 · p.67 · p.68 · p.69 · p.70 · p.71
- **Ceremonias** — normativas-fs2 p.66 · p.68 · p.70
- **Críticas** — normativas-fs2 p.67 · p.69
