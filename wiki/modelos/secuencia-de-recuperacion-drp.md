---
id: aspectos-de-seguridad-informatica/modelos/secuencia-de-recuperacion-drp
tipo: modelo
tema: continuidad-del-negocio
fuentes: [bcp-drp-clase p.28, bcp-drp-clase p.29, bcp-drp-clase p.31, bcp-drp-clase p.32, bcp-drp-clase p.33]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Modelo de la secuencia de recuperación del DRP

El DRP no restaura en cualquier orden. El modelo fija en qué orden se recupera, por qué puertas de control pasa la restauración y cuándo se da por terminada.

## Qué modela

El DRP "hereda objetivos del BIA y límites de la arquitectura", y se mira en tres capas: negocio ("Servicio · nivel mínimo · MTPD · RTO · RPO · WRT"), diseño ("Dependencias · patrón · capacidad · seguridad · terceros") y ejecución ("Declarar · restaurar · validar · reconectar · retornar"). Sobre la ejecución, la fuente describe una secuencia por capas y cinco puertas.

## Axiomas

El principio rector es que "La secuencia de recuperación sigue dependencias, no organigramas". Se recupera por orden: 0 seguridad, energía, conectividad y acceso; 1 identidad, DNS, hora, certificados y gestión; 2 datos, almacenamiento, colas e integraciones; 3 aplicaciones y servicios prioritarios; 4 canales, usuarios y procesos de negocio.

La restauración completa pasa por "cinco puertas de control": Declarar, Preparar, Restaurar, Validar y Liberar. Y no termina antes de tiempo: "La recuperación termina cuando negocio, datos y seguridad coinciden", con validaciones técnica, de datos, de negocio y de seguridad.

## Limitaciones

El modelo no cubre el regreso: "Failover rápido sin failback seguro deja una deuda peligrosa". El failback exige "Ventana aprobada", "Sincronización y reconciliación", "Congelamiento de cambios" y "Plan de reversa". Fallar ahí deja el servicio en el alterno sin camino de vuelta.

## Críticas

El objetivo se incumple por suma de etapas: "Si la suma de decisión + preparación + restauración + validación supera el RTO, existe una brecha." Medir solo el tiempo técnico es la señal de alerta que marca la fuente.

## Relacionado

[[definiciones/objetivos-de-recuperacion]] · [[comparativas/arquitecturas-de-recuperacion]] · [[practicas/backups-que-se-pueden-restaurar]]

## Procedencia

- **Qué modela** — bcp-drp-clase p.28
- **Axiomas** — bcp-drp-clase p.29 · p.31 · p.33
- **Limitaciones** — bcp-drp-clase p.32
- **Críticas** — bcp-drp-clase p.28 · p.43
