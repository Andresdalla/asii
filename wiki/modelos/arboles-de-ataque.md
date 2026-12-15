---
id: aspectos-de-seguridad-informatica/modelos/arboles-de-ataque
tipo: modelo
tema: desarrollo-seguro
fuentes: [devsecops-clase p.45, devsecops-clase p.46]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo de árboles de ataque

Los árboles de ataque representan el razonamiento lógico para materializar una amenaza. Sirven para visualizar ataques complejos que STRIDE solo nombra.

## Qué modela

Un objetivo del adversario como raíz y las formas de alcanzarlo como ramas. Ejemplo: "Robar datos de clientes" con las rutas comprometer credenciales, explotar la API, abusar permisos, acceder a un backup o comprometer un proveedor.

## Axiomas

Dos operadores: "AND: varias condiciones deben cumplirse juntas. OR: basta con una ruta alternativa." Cada rama puede valorarse con DREAD y "la amenaza raíz toma el máximo de sus ramas críticas".

## Limitaciones

El árbol solo contiene los caminos que el equipo imagina. Por eso se parte de un DFD y de las categorías de STRIDE. Cada amenaza se documenta con título, objetivo, tipo STRIDE, riesgo, árbol, mitigación, estado y ticket.

## Críticas

Un ejemplo de camino documentado: "Cambiar ID → saltar autorización", para el acceso no autorizado a historias clínicas, con mitigación "Autorización por objeto, logging, pruebas negativas".

## Relacionado

[[definiciones/stride]] · [[definiciones/dread-y-priorizacion-de-amenazas]] · [[practicas/modelado-de-amenazas]]

## Procedencia

- **Qué modela** — devsecops-clase p.45
- **Axiomas** — devsecops-clase p.45 · p.51
- **Limitaciones** — devsecops-clase p.46 · incluye comentario del sistema
- **Críticas** — devsecops-clase p.46
