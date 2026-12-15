---
id: aspectos-de-seguridad-informatica/definiciones/ssrf
tipo: definicion
tema: desarrollo-seguro
fuentes: [devsecops-clase p.118, devsecops-clase p.119, devsecops-clase p.120, devsecops-clase p.121]
estado: completo
dominio: 0
actualizado: 2026-10-29
---

# Definición de SSRF (Server-Side Request Forgery)

SSRF hace que el servidor haga pedidos que el atacante no podría hacer directamente. Es peligroso porque el servidor suele tener acceso a recursos internos.

## Enunciado

"La vulnerabilidad de falsificación de solicitud del lado del servidor (SSRF) permite a un atacante manipular la solicitud y provocar que la aplicación del lado del servidor realice solicitudes a una ubicación no deseada (interna o externa)." En el caso típico el atacante podría provocar "que el servidor se conecte a servicios exclusivamente internos dentro de la infraestructura de la organización". Habilita enumeración de la red, plataforma de ataque y movimiento lateral.

## Ejemplo

La función de subir una imagen de perfil por URL es vulnerable: "la URL de la imagen fluye directamente a const imageRequest = request.get(url) directamente desde const url = req.body.imageUrl sin ninguna validación de entrada".

## Contraejemplo

La versión corregida valida tres cosas: el protocolo de la solicitud (solo http o https), el host (una lista blanca de dominios permitidos) y la extensión del archivo (jpg, jpeg, png, svg, gif). Con esa validación una URL a un servicio interno se rechaza.

## Confusiones frecuentes

Se confunde con una inyección o con XSS. La diferencia es que el pedido malicioso sale del servidor y no del navegador del usuario. La medida principal es "Deny by default, whitelist y validación".

## Relacionado

[[comparativas/vulnerabilidades-owasp-top-10]] · [[modelos/zero-trust]]

## Procedencia

- **Enunciado** — devsecops-clase p.118 · p.119
- **Ejemplo** — devsecops-clase p.120
- **Contraejemplo** — devsecops-clase p.121
- **Confusiones frecuentes** — devsecops-clase p.118 · incluye comentario del sistema
