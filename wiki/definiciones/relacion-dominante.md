---
id: aspectos-de-seguridad-informatica/definiciones/relacion-dominante
tipo: definicion
tema: control-de-acceso
fuentes: [accesos-fs3 p.30, accesos-fs3 p.31]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Definición de la relación dominante entre etiquetas

La relación dominante decide cuándo una etiqueta de autorización alcanza a una etiqueta de sensibilidad. Es el ladrillo formal sobre el que se construye Bell-LaPadula y también Biba.

## Enunciado

Dado un conjunto de etiquetas de seguridad (L, C), "compuesto por los niveles jerárquicos L y de categorías C, podemos definir una relación de ordenamiento entre etiquetas". La definición: "(L₁, C₁) domina (L₂, C₂) si y solo si L₁ ≥L₂ en el ordenamiento de los niveles, y C₂ ⊆C₁ en el conjunto de los contenedores". Se escribe (L₁, C₁) ≥ (L₂, C₂). Dicho en palabras: el nivel de la primera es mayor o igual y sus categorías incluyen todas las de la segunda.

## Ejemplo

La tabla de la fuente: (Secreto: {Criptografía}) domina a (Confidencial: {Criptografía}), "Si". Y (Secreto: {Nuclear}) domina a (No clasificado: {}), "Si", porque el conjunto vacío está contenido en cualquier conjunto.

## Contraejemplo

(Secreto: {Criptografía, Nuclear}) no domina a (Super Seguro: {Criptografía}): "No". El nivel Secreto es menor que Super Seguro, así que no alcanza aunque tenga una categoría de más.

## Confusiones frecuentes

La relación es un orden parcial: "hay etiquetas de seguridad A y B, tales que ni A ≥ B ni B ≥ A". Dos etiquetas con categorías disjuntas no son comparables. Qué se hace con esta relación en [[modelos/bell-lapadula]].

## Relacionado

[[modelos/etiquetas-de-sensibilidad-y-autorizacion]] · [[modelos/bell-lapadula]] · [[modelos/biba]]

## Procedencia

- **Enunciado** — accesos-fs3 p.30
- **Ejemplo** — accesos-fs3 p.31
- **Contraejemplo** — accesos-fs3 p.31
- **Confusiones frecuentes** — accesos-fs3 p.30
