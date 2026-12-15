---
id: aspectos-de-seguridad-informatica/definiciones/stride
tipo: definicion
tema: desarrollo-seguro
fuentes: [devsecops-clase p.41, devsecops-clase p.42, devsecops-clase p.43, devsecops-clase p.44]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Definición de STRIDE

STRIDE ordena las amenazas en seis categorías, cada una vinculada a una propiedad de seguridad. Se aplica a cada componente, flujo y frontera del DFD.

## Enunciado

Modelo "creado en Microsoft por Praerit Garg y Loren Kohnfelder". Las categorías: S Spoofing Identity ("¿Alguien puede hacerse pasar por usuario, servicio o servidor?"), T Tampering with Data ("¿Alguien puede modificar datos, mensajes o configuración?"), R Repudiation ("¿Alguien puede negar una acción sin evidencia en contra?"), I Information Disclosure, D Denial of Service y E Elevation of Privilege ("¿Un usuario limitado puede obtener privilegios mayores?").

## Ejemplo

Ejemplos de la clase: Spoofing es "Phishing, DNS spoofing, access point falso"; Tampering, "MITM, ACL débiles, defacement"; Repudiation, "Falta de logs de auditoría o logs modificables"; Information Disclosure, "BD expuesta, criptografía débil, errores detallados"; DoS, "DDoS, consumo de recursos"; Elevation, "Funciones de admin accesibles por usuario común".

## Contraejemplo

STRIDE no es una lista de ataques concretos sino de tipos: "La matriz no reemplaza el análisis; ayuda a revisar sistemáticamente dónde mirar". No todas las categorías aplican a todos los componentes: la API de negocio puede tener las seis y el usuario externo solo algunas.

## Confusiones frecuentes

Las preguntas críticas sobre propiedades, confidencialidad, integridad, disponibilidad, privilegios y trazabilidad, se mapean a STRIDE: "Cada respuesta debe convertirse en amenaza documentada, no quedar como comentario informal". Para la tríada CIA ver [[definiciones/cia-y-aspectos-de-seguridad]].

## Relacionado

[[practicas/modelado-de-amenazas]] · [[modelos/dfd-diagrama-de-flujo-de-datos]] · [[modelos/arboles-de-ataque]]

## Procedencia

- **Enunciado** — devsecops-clase p.42
- **Ejemplo** — devsecops-clase p.43
- **Contraejemplo** — devsecops-clase p.44
- **Confusiones frecuentes** — devsecops-clase p.41
