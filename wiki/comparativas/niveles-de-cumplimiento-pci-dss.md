---
id: aspectos-de-seguridad-informatica/comparativas/niveles-de-cumplimiento-pci-dss
tipo: comparativa
tema: normativa-y-regulacion
fuentes: [normativas-fs2 p.72, normativas-fs2 p.73]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Niveles de cumplimiento y cuestionarios SAQ en PCI DSS

El volumen anual de transacciones define cómo un comercio debe demostrar que cumple PCI DSS. Los niveles bajos usan autoevaluación y el más alto exige un auditor externo.

## Tabla

| Nivel | Transacciones anuales | Validación |
|---|---|---|
| 1 | "Más de 6 millones" | Informe de Cumplimiento (RoC) de un QSA y escaneo trimestral por un ASV |
| 2 | 1.000.000 a 6.000.000 | Cuestionarios de Autoevaluación (SAQ) y escaneo trimestral por un ASV |
| 3 | 20.000 a 1.000.000 | SAQ y escaneo trimestral por un ASV |
| 4 | 20.000 o menos | SAQ y escaneo trimestral por un ASV |

Los SAQ varían con la infraestructura de pagos: SAQ A (tercerizan "el 100% del procesamiento"), SAQ A-EP (la página de pago está en su servidor pero envían los datos a un tercero), SAQ B-IP (terminales POS por red IP que no almacenan datos) y SAQ D ("el cuestionario completo").

## Criterio de decisión

Lo que define el formulario es cuánto del procesamiento de tarjetas queda en los sistemas propios. Cuanto más se terceriza, más corto el SAQ; si el comercio almacena o transmite datos directamente, corresponde el SAQ D.

## Cuándo elegir cada uno

El nivel no se elige: lo determina el volumen. El SAQ lo determina la arquitectura de pagos: A, A-EP, B-IP o D, según la tabla.

## Relacionado

[[frameworks/pci-dss]]

## Procedencia

- **Tabla** — normativas-fs2 p.72 · p.73
- **Criterio de decisión** — normativas-fs2 p.73 · incluye comentario del sistema
- **Cuándo elegir cada uno** — normativas-fs2 p.72 · p.73
