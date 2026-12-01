# ADR-0002: Despliegue contenerizado en AWS EC2 t3.micro con Docker Compose

* **Estado:** Aceptada
* **Fecha:** 2026-11-28
* **Autores:** Santiago López Ramírez (`@slopezruni`), Nicol Segovia, José Cárdenas

## Contexto
El equipo desarrolla TiendaLocal en equipos Windows (`DESKTOP-OJLIADV` con Docker Desktop y Git Bash) y despliega el sistema en la nube sobre AWS (`us-east-2`, cuenta `ASI-G03-TiendaLocal`) para las pruebas en clase y el parcial en vivo del 8 de diciembre. Se necesita un esquema de despliegue reproducible que elimine diferencias entre local y servidor, levante el entorno completo en pocos minutos, recupere contenedores ante fallos y permita detener la instancia entre sesiones para cuidar los créditos disponibles (`$118.72 USD`).

## Decisión
Se despliegan los tres servicios (`proxy`, `api` y `db`) con **Docker Compose** sobre una única instancia **AWS EC2 `t3.micro`** (`tiendalocal-web`, Ubuntu 24.04 LTS) dentro de la subred pública `tiendalocal-subnet-public1-us-east-2a` de `tiendalocal-vpc` (`10.0.0.0/16`), aprovisionada con `infra/nube/user-data.sh`.

* La base de datos PostgreSQL 17 persiste su información en el volumen `tiendalocal_datos` sobre el disco EBS `gp3` de la instancia.
* Las variables sensibles (`DB_PASSWORD`, `PUERTO_WEB=80`) se configuran únicamente en el archivo `.env` dentro de la instancia (a partir de `.env.example`), manteniendo `.env` y la llave `*.pem` fuera de Git mediante `.gitignore`.
* Fuera de horario de clase y pruebas, la instancia se conserva en estado **`Stopped` (detenida, no terminada)** y la VPC permanece creada para reencender y validar en vivo sin reconstruir la infraestructura.

## Alternativas descartadas
1. **Instalación manual nativa de Nginx, Node.js 24 y PostgreSQL 17 directamente sobre Ubuntu sin contenedores:** Descartada porque rompe la paridad entre Windows local y Linux en AWS, incrementa el tiempo de aprovisionamiento por encima de los 5 minutos y dificulta replicar el aislamiento de redes (`tiendalocal_publica`, `tiendalocal_aplicacion`, `tiendalocal_datos`).
2. **Despliegue en servicios gestionados AWS ECS Fargate + Amazon RDS:** Descartada en esta fase porque incrementa la complejidad de configuración y genera costos fijos mensuales que superan el límite de `$10.00 USD/mes` establecido en `RNF-08`.

## RNF que la justifica
* **RNF-04 (Seguridad — Gestión de secretos):** mantiene `0` secretos reales (`.env`, `.pem`, contraseñas de BD) en el repositorio Git.
* **RNF-05 (Disponibilidad y Tolerancia a fallos):** los *healthchecks* de `api` y `db` junto con la política de reinicio de Docker Compose permiten recuperar un contenedor caído en `<= 15 segundos`.
* **RNF-06 (Recuperación ante desastres — RTO y RPO):** combinar `infra/nube/user-data.sh`, `docker-compose.yml` y respaldos diarios `pg_dump` permite restaurar el servicio en `RTO <= 15 minutos` con `RPO <= 24 horas`.
* **RNF-07 (Portabilidad y Despliegue reproducible):** aprovisiona el entorno desde cero en `<= 5 minutos` copiando `.env.example` a `.env` y ejecutando `docker compose up -d --build`.
* **RNF-08 (Costo operativo en nube):** deteniendo la instancia fuera de uso académico el costo proyectado es `~$0.88 USD/mes` (solo almacenamiento EBS `gp3` + horas puntuales de encendido), frente a `~$11.88 USD/mes` encendida 24/7.

## Evento que obligaría a revertirla
Si TiendaLocal pasa a operación comercial continua con requisito de alta disponibilidad Multi-AZ (`SLA >= 99.9%`), recuperación *point-in-time* con `RPO < 5 minutos` o separación física obligatoria entre aplicación y base de datos, se migrará PostgreSQL a **Amazon RDS** en la subred privada (`tiendalocal-subnet-private1-us-east-2a`) y el cómputo de `proxy`/`api` a **AWS ECS Fargate**.
