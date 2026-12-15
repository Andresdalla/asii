---
id: aspectos-de-seguridad-informatica/definiciones/dread-y-priorizacion-de-amenazas
tipo: definicion
tema: desarrollo-seguro
fuentes: [devsecops-clase p.48, devsecops-clase p.49, devsecops-clase p.50, devsecops-clase p.51]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Definición de DREAD y priorización de amenazas

Una vez identificadas las amenazas, hay que ordenarlas. DREAD puntúa cada una en cinco dimensiones, y el riesgo se calcula multiplicando probabilidad por impacto.

## Enunciado

"Riesgo = Probabilidad × Impacto". DREAD son cinco dimensiones: Damage ("¿Qué tanto daño puede hacer?"), Reproducibility ("¿Qué tan repetible es el ataque?"), Exploitability ("¿Cuánto esfuerzo requiere explotarlo?"), Affected users ("¿A cuántos usuarios o sistemas afecta?") y Discoverability ("¿Qué tan fácil es descubrir la debilidad?"). El principio: "primero tratar lo que combina alto impacto con alta probabilidad o alta facilidad de explotación".

## Ejemplo

Una API que devuelve datos por ID: BOLA con 9, 9, 8, 8 y 10 da un promedio de 8,8 y prioridad 1; DoS por endpoint sin rate limit da 7,8; log insuficiente para repudiación 6,6; error detallado que revela el stack 6,6. El promedio es el puntaje que ordena la lista.

## Contraejemplo

Los números no son una verdad: "El objetivo no es asignar números perfectos, sino tomar mejores decisiones". Y sin una razón clara, conviene asumir alta detectabilidad: "ayuda a no subestimar riesgos".

## Confusiones frecuentes

Se confunde con CVSS, que mide la severidad de una vulnerabilidad pública ya catalogada, ver [[definiciones/cve-cwe-cvss-y-epss]]. DREAD puntúa amenazas de un diseño concreto durante el modelado. Para el riesgo en general ver [[definiciones/riesgo-inherente-residual-y-objetivo]].

## Relacionado

[[practicas/modelado-de-amenazas]] · [[comparativas/estrategias-de-mitigacion-de-amenazas]] · [[modelos/arboles-de-ataque]]

## Procedencia

- **Enunciado** — devsecops-clase p.48 · p.49
- **Ejemplo** — devsecops-clase p.51
- **Contraejemplo** — devsecops-clase p.48 · p.50
- **Confusiones frecuentes** — devsecops-clase p.71 · incluye comentario del sistema
