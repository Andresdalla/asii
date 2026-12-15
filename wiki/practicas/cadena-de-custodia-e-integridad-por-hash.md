---
id: aspectos-de-seguridad-informatica/practicas/cadena-de-custodia-e-integridad-por-hash
tipo: practica
tema: forense-digital
fuentes: [forense-fs5 p.32, forense-fs5 p.33]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Cadena de custodia e integridad por hash

La evidencia sirve en juicio si se puede demostrar quién la tocó y que no cambió. La cadena de custodia documenta lo primero y el hash prueba lo segundo.

## Qué es

Cadena de custodia: "Se debe documentar quién obtuvo cada evidencia y quién la manipula." Cada vez que se almacena, "debe guardarse en un sobre sellado e identificarse, fecha, hora y persona que la manipuló". Para demostrar que una imagen es copia fiel se usa hashing (MD5, SHA1, SHA256), un "Algoritmo matemático que produce una valor único". El valor "es utilizado como marca de integridad".

## Cuándo aplica

En todo el ciclo de vida de la evidencia. El mismo hash "se puede utilizar para demostrar que la imagen no ha sido cambiada, desde el momento inicial hasta cualquier otro momento", y en la examinación se verifica la integridad de la imagen con MD5 o SHA1.

## Cuándo NO aplica

El hash no prueba autoría ni cuándo se creó el contenido: solo que los bits no cambiaron desde que se calculó. Es una lectura del sistema. Si la evidencia está expuesta a "Calor", "Humedad" o "Campos magnéticos", además hay que protegerla físicamente.

## Antipatrón

Una cadena con eslabones sin registrar. Los "Cambios que se realicen en los datos, producen valores diferentes", y sin registro de quién manipuló cada evidencia, la integridad no se puede sostener ante un tribunal.

## Relacionado

[[practicas/recoleccion-e-imagen-forense]] · [[modelos/firma-digital]] · [[definiciones/principios-forenses-y-las-tres-aes]]

## Procedencia

- **Qué es** — forense-fs5 p.32 · p.33
- **Cuándo aplica** — forense-fs5 p.33 · p.34
- **Cuándo NO aplica** — forense-fs5 p.32 · incluye comentario del sistema
- **Antipatrón** — forense-fs5 p.33 · incluye comentario del sistema
