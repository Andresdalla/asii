---
id: aspectos-de-seguridad-informatica/practicas/recoleccion-e-imagen-forense
tipo: practica
tema: forense-digital
fuentes: [forense-fs5 p.19, forense-fs5 p.22, forense-fs5 p.23, forense-fs5 p.24, forense-fs5 p.25, forense-fs5 p.26, forense-fs5 p.29, forense-fs5 p.31]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Recolección e imagen forense

Recolectar es la fase donde más fácil se contamina la evidencia. La práctica es documentar la escena, duplicar con write blockers y trabajar siempre sobre una copia bit a bit.

## Qué es

Se documenta con "fotos y notas detalladas de todo" y de las conexiones entre dispositivos, y "NO ALTERAR NADA EN LA ESCENA". Regla básica: "Haga dos o más copias digitales de las unidades de almacenamiento. Nunca trabaje sobre el original, a menos que no exista otra alternativa." La copia forense (bitstream) es bit a bit: captura "datos residuales y ocultos (p.ej.: Slack Spaces, Swap, Residuos, Espacio no Utilizado, Archivos Borrados, etc.)", porque "Generalmente el 'humo del arma' se encuentra en la información residual".

## Cuándo aplica

Siempre que haya dispositivos de almacenamiento. Una copia de archivos "no recupera todas las áreas de datos del dispositivo". La evidencia digital "se puede duplicar sin degradación entre copia y copia". Los write blockers permiten duplicar "evitando cualquier alteración del original"; los de hardware "son el estándar de la industria".

## Cuándo NO aplica

El duplicado no sustituye al análisis en vivo cuando la evidencia es volátil, ver [[modelos/fases-del-proceso-forense]]. Y el espacio slack no es un archivo: es "el espacio de almacenamiento sobrante dentro de la asignación de un archivos que no está siendo utilizado por sus datos".

## Antipatrón

Poner el dispositivo original en la bahía de la copia: "perder toda la evidencia". La fuente recomienda practicar antes con el write blocker y usarlo "incluso cuando examina una copia".

## Relacionado

[[practicas/cadena-de-custodia-e-integridad-por-hash]] · [[definiciones/principios-forenses-y-las-tres-aes]]

## Procedencia

- **Qué es** — forense-fs5 p.22 · p.23 · p.24 · p.31
- **Cuándo aplica** — forense-fs5 p.24 · p.25 · p.26
- **Cuándo NO aplica** — forense-fs5 p.29 · incluye comentario del sistema
- **Antipatrón** — forense-fs5 p.26 · p.31
