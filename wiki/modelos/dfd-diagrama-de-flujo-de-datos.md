---
id: aspectos-de-seguridad-informatica/modelos/dfd-diagrama-de-flujo-de-datos
tipo: modelo
tema: desarrollo-seguro
fuentes: [devsecops-clase p.35, devsecops-clase p.36, devsecops-clase p.37, devsecops-clase p.38, devsecops-clase p.39]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo del diagrama de flujo de datos (DFD)

El DFD es la forma de descomponer una aplicación para encontrar dónde mirar amenazas. Muestra actores, procesos, almacenes, flujos y fronteras de confianza.

## Qué modela

Representa "componentes y cómo se mueven los datos entre ellos". La pregunta guía: "¿dónde se crean, reciben, transforman, almacenan o exponen datos sensibles?". No describe "el orden temporal exacto ni el flujo de control de ejecución". Hace visibles "las zonas donde la confianza cambia o los datos quedan expuestos".

## Axiomas

Cinco elementos: Actor externo, Proceso, Almacén de datos, Flujo de datos y Frontera. Reglas: "Cada proceso debe tener entrada y salida", "Todo flujo debe tener origen y destino", "No conectar almacenes directamente", los procesos se nombran con verbo más sustantivo ("Validar credenciales") y flujos, actores y almacenes con sustantivos. Se hace por iteraciones: contexto, nivel superior, detalle y componentes.

## Limitaciones

"El objetivo no es modelar todo al máximo detalle, sino encontrar dónde pueden aparecer amenazas." La regla práctica: el nivel suficiente es el que permite identificar amenazas relevantes y definir mitigaciones, para no caer en parálisis.

## Críticas

Un DFD incompleto oculta flujos: por eso la regla de que cada flujo tenga origen y destino evita "datos 'mágicos' o rutas no documentadas".

## Relacionado

[[practicas/modelado-de-amenazas]] · [[definiciones/stride]] · [[modelos/arboles-de-ataque]]

## Procedencia

- **Qué modela** — devsecops-clase p.35 · p.36
- **Axiomas** — devsecops-clase p.37 · p.38 · p.39
- **Limitaciones** — devsecops-clase p.35 · p.38
- **Críticas** — devsecops-clase p.39
