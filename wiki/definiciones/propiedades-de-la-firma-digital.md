---
id: aspectos-de-seguridad-informatica/definiciones/propiedades-de-la-firma-digital
tipo: definicion
tema: criptografia
fuentes: [cripto-fs4 p.120, cripto-fs4 p.121, cripto-fs4 p.122, cripto-fs4 p.123, cripto-fs4 p.124]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Definición de las propiedades de una firma digital

Una firma digital debe comportarse como la firma de un cheque físico. La clase lista cinco propiedades que el esquema de clave pública cumple.

## Enunciado

Si S envía un mensaje M a R con la firma f(S, M), se desea que sea: "Infalible: debe ser difícil para cualquier persona que no sea S producir f(S, M)", "Auténtica: R puede verificar que S firmo el documento M", "No Repudio: S no puede negar la producción de la firma", "A Prueba de Manipulaciones: después de ser transmitido, M no puede ser modificado" y "No Reutilizable: la firma no se puede separar y reutilizar para otro mensaje".

## Ejemplo

El esquema de clave pública cumple las cinco: infalible y no repudio porque "solo S puede utilizar" su clave privada; auténtica porque "una tercera parte puede verificar la firma con KS"; a prueba de manipulaciones porque "solo R puede eliminar la capa externa de la encriptación"; no reutilizable porque "la firma está estrechamente ligada al mensaje M". Muchas veces se firma un hash de M y no M, ver [[modelos/firma-digital]].

## Contraejemplo

Una firma manuscrita dibujada con el dedo sobre un PDF no cumple estas propiedades criptográficas: es solo una imagen que se puede copiar. Es una lectura del sistema, sobre las apps de firma de documentos que la clase menciona.

## Confusiones frecuentes

La analogía con el cheque pide que "La firma es parte del cheque, por lo que no puede ser fácilmente eliminada y reutilizado". No es lo mismo firma que cifrado: la firma prueba origen e integridad, el cifrado prueba confidencialidad.

## Relacionado

[[modelos/firma-digital]] · [[definiciones/funcion-hash-criptografica]] · [[modelos/rsa-y-autenticacion-con-clave-publica]]

## Procedencia

- **Enunciado** — cripto-fs4 p.121
- **Ejemplo** — cripto-fs4 p.123 · p.122
- **Contraejemplo** — cripto-fs4 p.153 · incluye comentario del sistema
- **Confusiones frecuentes** — cripto-fs4 p.120 · p.124 · incluye comentario del sistema
