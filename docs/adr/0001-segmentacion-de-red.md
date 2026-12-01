# ADR-0001: Segmentar el acceso por capas

- **Estado:** Aceptada
- **Fecha:** 2026-11-28
- **RNF relacionado:** RNF-03 (aislamiento de red)

## Contexto

La aplicación requiere una entrada web pública, pero la API y PostgreSQL no deben aceptar conexiones directas desde Internet. La evidencia del 28 de noviembre muestra `/api/health` respondiendo por el proxy y conexiones directas a los puertos 3000 y 5432 agotando el tiempo de espera.

## Decisión

Nginx es el único servicio publicado. El proxy reenvía `/api/` a la API; la API accede a PostgreSQL. En Compose, `proxy`, `api` y `db` comparten únicamente las redes necesarias y `api` y `db` no publican puertos.

## Alternativas descartadas

- Publicar los puertos 3000 y 5432 en el host: expone servicios internos y permite saltarse el proxy.
- Conectar el proxy directamente a la red de datos: amplía el alcance de un servicio que no necesita consultar PostgreSQL.

## Consecuencias

El tráfico público entra por HTTP al proxy. La disponibilidad de API y base depende de las redes internas y de los healthchecks definidos en Compose.

## Reversión

Revisar esta decisión si un requisito aprobado exige acceso externo directo a la API o a la base. Antes de cambiarla, actualizar RNF-03 y justificar autenticación, cifrado y filtrado del nuevo acceso.
