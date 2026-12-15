# Wiki de estudio — cómo se lee

Este directorio es una base de estudio, no un proyecto de código. Se rutea, no se recorre:
lo que abrís de más es contexto que después te falta para pensar. Leer el mapa cuesta una
fracción de leer el wiki, y alcanza para decidir.

## Protocolo de lectura — siempre en este orden

1. **`mapa.md` primero.** Una línea por página: `página · tipo · unidad · qué contiene`.
   Es el índice de ruteo y entra entero en contexto.
2. **Elegí ahí** qué páginas hacen falta para la pregunta concreta.
3. **Abrí solo esas**, por ruta directa.

Nunca `Read` en bucle sobre una carpeta, y nunca glob seguido de leer todo lo que devuelve.
Si `mapa.md` no alcanza para decidir, abrí como mucho tres páginas y volvé a decidir con eso.

## Filtrar sin abrir archivos

El frontmatter es greppable a propósito. Estas consultas contestan sin costo de lectura:

```bash
grep -rl "^tema: U3" .                    # páginas de una unidad
grep -rl "^tipo: teorema" .               # páginas de un tipo
grep -rl "^estado: esbozo" .              # lo que está a medio hacer
grep -rn "duda:" . --exclude=CLAUDE.md    # contradicciones entre fuentes
```

El `^` no es decorativo: ancla al frontmatter y evita que estos mismos ejemplos aparezcan
como resultado. `duda:` va en medio de línea, así que ahí se excluye este archivo a mano.

## Los cinco archivos de este directorio

| Archivo | Para qué sirve |
|---|---|
| `mapa.md` | ruteo del agente: leelo antes que nada |
| `index.md` | puerta de entrada humana, ordenada por unidad |
| `programa.md` | la espina dorsal: unidades y su cobertura. El wiki se audita contra esto |
| `dudas.md` | contradicciones entre fuentes, abiertas |
| `log.md` | qué se ingirió, cuándo y con qué resultado |

## Si vas a escribir una página

- **Frontmatter completo**: `id` (`materia/carpeta-plural/slug`), `tipo`, `tema`, `fuentes`,
  `estado`, `dominio`, `actualizado`.
- **Cierra con `## Procedencia`**, una línea por sección: `<fuente-id> p.N`, o
  `sin cita: comentario del sistema`. Una página sin esto no está terminada.
- **Lo literal se transcribe**: definiciones, enunciados, fórmulas y valores numéricos van
  textuales. Prohibido parafrasear. Lo elaborado por el sistema se declara como tal.
- **Cuerpo limpio**: sin emojis, sin citas intercaladas, en párrafos de 40-90 palabras y no
  en fichas. Ninguna cita ni fórmula queda flotando sola.
- **Enlaces `[[carpeta/slug]]`** dentro de la materia; entre materias, la forma completa
  `[[materia/carpeta/slug]]`.
- **Tope de 150 líneas por página.** Si se pasa, partila y enlazá las partes.
- **Sin fuente no hay página.** Nunca inventes contenido de la materia.

## Lo que no está acá

`/ingest`, `/resumen`, `/profesor` y `/lint`, los scripts de PDF y las plantillas de página
viven en el repo de la herramienta, no en esta carpeta. Para ingerir material o generar un
resumen hay que trabajar desde allá, invocando el comando con el slug de la materia. Acá se
consulta y se estudia.
