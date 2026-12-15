---
id: aspectos-de-seguridad-informatica/comparativas/politicas-de-integridad-de-biba
tipo: comparativa
tema: control-de-acceso
fuentes: [accesos-fs3 p.60, accesos-fs3 p.62, accesos-fs3 p.65, accesos-fs3 p.66, accesos-fs3 p.67, accesos-fs3 p.68]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Políticas de integridad de Biba: estricta, marca de agua inferior y anillo

Biba propuso tres políticas que difieren en cuánta confianza ponen en los sujetos. Compararlas muestra cómo se relaja la restricción a cambio de supuestos más fuertes.

## Tabla

| Política | Regla de lectura | Regla de escritura | Confianza en el sujeto |
|---|---|---|---|
| Integridad Estricta | Solo si "i(s) ≤ i(o)" | Solo si "i(o) ≤ i(s)" | "muy poca confianza"; restringe lecturas y escrituras |
| Marca de Agua Inferior | Se puede leer: "i'(s) = min jerárquico (i(s), i(o))" | Solo si "i(o) ≤ i(s)" | El sujeto baja de nivel al leer información inferior |
| Anillo | "Cualquier sujeto puede leer cualquier objeto, independientemente de los niveles de Integridad" | Solo si "i(o) ≤ i(s)" | "confía más en el sujeto", que filtra lo que recibe |

## Criterio de decisión

Lo que cambia es el supuesto sobre el sujeto. La marca de agua inferior puede disminuir "monótonamente el nivel de integridad de un sujeto innecesariamente", un problema conocido como "arrastrar la etiqueta". El anillo evita eso a costa de suponer que el sujeto filtra bien. Las tres "impiden que un sujeto escriba hacia arriba en Integridad".

## Cuándo elegir cada uno

- Estricta: cuando no se confía en los sujetos.
- Marca de agua inferior: cuando se acepta degradar al sujeto si lee información inferior.
- Anillo: cuando se confía en que los sujetos validan lo que leen.

## Relacionado

[[modelos/biba]] · [[modelos/bell-lapadula]]

## Procedencia

- **Tabla** — accesos-fs3 p.62 · p.65 · p.67
- **Criterio de decisión** — accesos-fs3 p.66 · p.68
- **Cuándo elegir cada uno** — accesos-fs3 p.60 · p.68 · incluye comentario del sistema
