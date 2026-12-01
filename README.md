# TiendaLocal

TiendaLocal es una aplicación web para pequeños comercios. Permite consultar productos y registrar pedidos con actualización transaccional del inventario. La arquitectura usa Nginx, una API Node.js/Express y PostgreSQL.

## Integrantes

Usuarios identificados en el historial de commits:

- [@CardenasGMP](https://github.com/CardenasGMP)
- [@slopezruni](https://github.com/slopezruni)

Confirmen que esta lista incluya a todo el grupo antes de entregar.

## Documentación

- [Requisitos no funcionales](docs/rnf.md)
- [C1: contexto](docs/arquitectura/c1-contexto.png) ([fuente draw.io](docs/arquitectura/c1-contexto.drawio))
- [C2: contenedores](docs/arquitectura/c2-contenedores.png) ([fuente draw.io](docs/arquitectura/c2-contenedores.drawio))
- [C3: componentes de la API](docs/arquitectura/c3-componentes.png) ([fuente draw.io](docs/arquitectura/c3-componentes.drawio))
- [Despliegue AWS](docs/despliegue.md)
- [Diagrama de despliegue](docs/arquitectura/despliegue.png) ([fuente draw.io](docs/arquitectura/despliegue.drawio))
- [Plan de red](docs/red.md)
- [Diagrama de red](docs/arquitectura/red.png) ([fuente draw.io](docs/arquitectura/red.drawio))
- [ADR 0001: segmentación de red](docs/adr/0001-segmentacion-de-red.md)
- [ADR 0002: consistencia del inventario](docs/adr/0002-consistencia-del-inventario.md)
- [ADR 0003: despliegue y costo](docs/adr/0003-despliegue-y-costo.md)

## Ejecución local

Consulta [MANUAL.md](MANUAL.md). Copia `.env.example` como `.env`, configura una clave local y ejecuta `docker compose up -d --build`.
