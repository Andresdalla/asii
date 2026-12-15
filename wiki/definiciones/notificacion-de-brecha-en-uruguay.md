---
id: aspectos-de-seguridad-informatica/definiciones/notificacion-de-brecha-en-uruguay
tipo: definicion
tema: gestion-de-incidentes
fuentes: [incidentes-clase p.29]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Definición de plazos de notificación de brechas en Uruguay

Los plazos legales corren desde que se constata la vulneración, no desde que el equipo termina de investigar. En Uruguay la norma obliga a actuar en horas, y por eso Legal/DPO entra temprano en el plan de respuesta.

## Enunciado

Cuando una brecha afecta datos personales, la clase transcribe: "Iniciar procedimientos para minimizar impacto dentro de las primeras 24 horas de constatada la vulneración." y "El responsable comunica a la URCDP dentro de 72 horas de conocida." Además: "Comunicar a titulares si existe afectación significativa de sus derechos." y "Al resolver, elaborar informe pormenorizado." La base normativa citada es "Ley 18.331 · Ley 19.670 · Decreto 64/020 · Guía URCDP".

## Ejemplo

Una exfiltración confirmada de datos de clientes a las 09:25 obliga a empezar el minimizado de impacto antes de las 09:25 del día siguiente y a comunicar a la URCDP dentro de las 72 horas. Es un cálculo del sistema sobre los plazos citados.

## Contraejemplo

Un incidente que no toca datos personales, como un DDoS, no dispara estos plazos de la URCDP, aunque pueda tener otras obligaciones sectoriales: "Legal/DPO valida alcance, contenido y obligaciones sectoriales."

## Confusiones frecuentes

Las 24 horas son para iniciar procedimientos de minimización y las 72 para comunicar a la URCDP: son dos relojes distintos, como en [[definiciones/evento-incidente-crisis]] los términos parecidos miden cosas distintas.

## Relacionado

[[practicas/comunicacion-y-evidencia-en-incidentes]] · [[frameworks/roles-e-incident-command]]

## Procedencia

- **Enunciado** — incidentes-clase p.29
- **Ejemplo** — incidentes-clase p.29 · sin cita: comentario del sistema
- **Contraejemplo** — incidentes-clase p.29 · incluye comentario del sistema
- **Confusiones frecuentes** — sin cita: comentario del sistema
