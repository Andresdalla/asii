---
id: aspectos-de-seguridad-informatica/practicas/backups-que-se-pueden-restaurar
tipo: practica
tema: continuidad-del-negocio
fuentes: [bcp-drp-clase p.10, bcp-drp-clase p.30]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Backups que se pueden restaurar

Tener copias no es lo mismo que poder recuperar. La clase pide que el backup se pruebe: es la práctica que convierte un RPO escrito en un RPO que se cumple.

## Qué es

La fuente lo condensa así: "Un backup solo cuenta si está aislado, íntegro y restaurable". Se organiza en tres verbos. Resistir: "Copias separadas del dominio de falla, cifradas, protegidas contra borrado y con accesos segregados." Conocer: "Cobertura de datos, configuración, código, secretos, SaaS y dependencias; retención alineada al RPO." Demostrar: "Restauraciones periódicas, verificación de integridad, tiempos medidos y evidencia de aplicaciones funcionales."

## Cuándo aplica

Siempre que haya un RPO que cumplir y datos que no se puedan reconstruir de otra forma. Aplica con más fuerza ante ransomware, porque la copia que está en el mismo dominio de falla también cae.

## Cuándo NO aplica

El backup por sí solo no alcanza para un RTO de minutos: un respaldo con reconstrucción tarda "Horas–días" según [[comparativas/arquitecturas-de-recuperacion]]. Ahí hace falta standby o activo-activo.

## Antipatrón

El backup nunca probado. La fuente lo nombra como principio: "Backup, proveedor, sitio alterno o procedimiento manual cuentan solo si fueron verificados." En las métricas aparece como señal de alerta, "Promesas no ensayadas".

## Relacionado

[[definiciones/objetivos-de-recuperacion]] · [[comparativas/arquitecturas-de-recuperacion]] · [[practicas/ejercicios-y-pruebas-de-continuidad]]

## Procedencia

- **Qué es** — bcp-drp-clase p.30
- **Cuándo aplica** — bcp-drp-clase p.30 · incluye comentario del sistema
- **Cuándo NO aplica** — bcp-drp-clase p.21 · incluye comentario del sistema
- **Antipatrón** — bcp-drp-clase p.10 · p.43
