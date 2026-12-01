# TiendaLocal — Arquitectura de Sistemas (Hito 1)

> **Comercio electrónico para pequeños comercios:** *"Las tiendas del barrio, con inventario que no se vende dos veces."*

**TiendaLocal** es una plataforma web orientada a pequeños comercios que gestiona catálogo de productos, registro de pedidos y control transaccional de inventario en tiempo real. Está construida sobre una arquitectura de tres capas aisladas (**Nginx**, **Node.js/Express** y **PostgreSQL 17**) contenerizada con Docker Compose y desplegada en **AWS EC2 (`us-east-2`)**.

---

## Integrantes del grupo

| Nombre completo | Usuario de GitHub |
| :--- | :--- |
| Santiago López Ramírez | [@slopezruni](https://github.com/slopezruni) |
| Nicol Segovia | `@[COMPLETAR_USUARIO_NICOL]` |
| José Cárdenas | `@[COMPLETAR_USUARIO_JOSE]` |

* **Curso:** Arquitectura de Sistemas — 2026-2
* **Institución:** Institución Universitaria Antonio José Camacho (UNIAJC)

---

## Resumen de la arquitectura

El reto principal del proyecto es evitar la **sobreventa (stock negativo)** en compras concurrentes sin exponer los servicios internos hacia Internet. Para lograrlo, el tráfico externo ingresa únicamente por el proxy reverso (`:80`), las capas se comunican mediante tres redes internas aisladas y PostgreSQL valida y descuenta existencias dentro de transacciones ACID con bloqueo por fila (`SELECT ... FOR UPDATE`).

| Capa | Servicio / Contenedor | Tecnología | Puerto / Exposición | Red Docker |
| :--- | :--- | :--- | :--- | :--- |
| **Entrada y Frontend** | `tiendalocal-proxy-1` | `nginx:1.27-alpine` + HTML/CSS/JS | `80:80/tcp` en AWS (`8080:80` en local) | `tiendalocal_publica`, `tiendalocal_aplicacion` |
| **Lógica y API REST** | `tiendalocal-api-1` | `Node.js 24` + `Express` (`tiendalocal-api:1.0`) | `3000/tcp` solo interno (sin publicación al host) | `tiendalocal_aplicacion`, `tiendalocal_datos` |
| **Persistencia** | `tiendalocal-db-1` | `postgres:17-alpine` + volumen EBS `gp3` | `5432/tcp` solo interno (sin `ports:` en host) | `tiendalocal_datos` |

---

## Entregables del Hito 1

### 1. Requisitos No Funcionales (RNF)
* **[docs/rnf.md](docs/rnf.md)** — 8 requisitos no funcionales medibles (rendimiento p95 y throughput, aislamiento de red, gestión de secretos, disponibilidad, recuperación RTO/RPO, reproducibilidad y costo operativo en nube).

### 2. Arquitectura y Plan de Red (`draw.io` + `PNG`)
* **C1 — Contexto del sistema:** [Ver imagen (PNG)](docs/arquitectura/c1-contexto.png) · [Fuente editable (.drawio)](docs/arquitectura/c1-contexto.drawio)
* **C2 — Contenedores:** [Ver imagen (PNG)](docs/arquitectura/c2-contenedores.png) · [Fuente editable (.drawio)](docs/arquitectura/c2-contenedores.drawio)
* **C3 — Componentes (API REST):** [Ver imagen (PNG)](docs/arquitectura/c3-componentes.png) · [Fuente editable (.drawio)](docs/arquitectura/c3-componentes.drawio)
* **Arquitectura de despliegue en AWS:** [Ver imagen (PNG)](docs/arquitectura/despliegue.png) · [Fuente editable (.drawio)](docs/arquitectura/despliegue.drawio)
* **Plan de red y aislamiento:** [Documento red.md](docs/arquitectura/red.md) · [Ver imagen (PNG)](docs/arquitectura/red.png) · [Fuente editable (.drawio)](docs/arquitectura/red.drawio)

### 3. Registros de Decisiones de Arquitectura (ADR)
* **[ADR-0001](docs/adr/0001-aislamiento-en-tres-redes-y-proxy-reverso-nginx.md):** Aislamiento en tres redes internas y proxy reverso con Nginx.
* **[ADR-0002](docs/adr/0002-despliegue-contenerizado-en-ec2-t3-micro-con-docker-compose.md):** Despliegue contenerizado en AWS EC2 `t3.micro` con Docker Compose.
* **[ADR-0003](docs/adr/0003-control-transaccional-de-inventario-y-compras-en-postgresql.md):** Control transaccional de inventario y compras en PostgreSQL *(reto del proyecto)*.

### 4. Despliegue y Evidencias en AWS
* **[docs/despliegue.md](docs/despliegue.md)** — Configuración en `us-east-2` (`tiendalocal-vpc`, `sg-tiendalocal-web`, `tiendalocal-web`), pruebas externas de aislamiento (`:80` activo, `:3000` y `:5432` bloqueados), evidencias y análisis de costo frente a `RNF-08`.

---

## Estructura del repositorio

```text
.
├── docs/
│   ├── adr/                 # Registros de decisiones de arquitectura (0001, 0002, 0003)
│   ├── arquitectura/        # Diagramas C1, C2, C3, despliegue y red (.drawio + .png) y red.md
│   ├── Evidencias/          # Capturas de puesta a punto, aislamiento y despliegue en AWS
│   ├── despliegue.md        # Documentación del despliegue en AWS y análisis de costos
│   └── rnf.md               # 8 Requisitos No Funcionales
├── infra/                   # Scripts de aprovisionamiento en nube (user-data.sh)
├── src/                     # Código fuente del frontend, API Express y esquema PostgreSQL
├── .env.example             # Plantilla de variables de entorno (sin secretos reales)
├── .gitignore               # Excluye .env, *.pem, node_modules/ y artefactos locales
├── docker-compose.yml       # Orquestación de proxy, api, db y tres redes aisladas
└── README.md