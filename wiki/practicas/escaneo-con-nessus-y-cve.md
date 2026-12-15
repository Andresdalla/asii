---
id: aspectos-de-seguridad-informatica/practicas/escaneo-con-nessus-y-cve
tipo: practica
tema: hacking-y-pentesting
fuentes: [hacking-pentest-clase p.65, hacking-pentest-clase p.66, hacking-pentest-clase p.67, hacking-pentest-clase p.68, hacking-pentest-clase p.69, hacking-pentest-clase p.70, hacking-pentest-clase p.71, hacking-pentest-clase p.72, hacking-pentest-clase p.75]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Escaneo de vulnerabilidades con Nessus y CVE

Nessus es el escáner de vulnerabilidades de referencia de la clase, y CVE es el vocabulario común que permite nombrar lo que encuentra. Juntos muestran cómo se pasa de una lista de objetivos a una lista de hallazgos clasificados.

## Qué es

Nessus es una "Herramienta open source de escaneo de seguridad que surge en 1998"; "Dejó de ser open souce en 2005" pero mantiene versión gratuita, y "Actualmente sigue siendo el escaner de vulnerabilidades más popular". Los plugins "son los scripts que realizan el test de vulnerabilidades", escritos en NASL. Se definen objetivos (host, IP, subred, rango) y un método de escaneo, "Seguro" o "Destructivo". Los reportes clasifican en "Críticos", "Alto", "Medio", "Bajo" e "Informacional", con "Número CVE". CVE "Intenta estandarizar el nombre de las vulnerabilidades".

## Cuándo aplica

Para escanear hosts y redes con un resultado normalizado. Nessus tiene arquitectura "cliente/servidor": el servidor puede estar en otro equipo y el cliente es la interfaz. Netcat es una utilidad para "establecer conexiones de red sobre UDP o TCP".

## Cuándo NO aplica

El escaneo en modo destructivo no se usa en producción sin acuerdo: ver [[practicas/limites-y-pruebas-peligrosas-en-pentesting]]. Y los escáneres "solo encuentran vulnerabilidades conocidas".

## Antipatrón

Entregar la salida del escáner como reporte. Las calificaciones pueden requerir "un ajuste basado en otra información desarrollada durante la prueba".

## Relacionado

[[practicas/reporte-de-pentest]] · [[modelos/fases-de-un-pentest]] · [[practicas/infraestructura-segura-para-pentesting]]

## Procedencia

- **Qué es** — hacking-pentest-clase p.65 · p.67 · p.68 · p.69 · p.70 · p.71
- **Cuándo aplica** — hacking-pentest-clase p.72 · p.75
- **Cuándo NO aplica** — hacking-pentest-clase p.20 · p.58
- **Antipatrón** — hacking-pentest-clase p.60
