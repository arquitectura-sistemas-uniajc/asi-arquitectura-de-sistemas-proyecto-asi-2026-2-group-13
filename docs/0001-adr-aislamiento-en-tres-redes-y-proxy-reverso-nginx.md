# ADR-0001: Aislamiento en tres redes internas y proxy reverso con Nginx

* **Estado:** Aceptada
* **Fecha:** 2026-11-28
* **Autores:** Santiago López Ramírez (`@slopezruni`), Nicol Segovia, José Cárdenas

## Contexto
**TiendaLocal** está conformada por tres servicios contenerizados (`tiendalocal-proxy-1` con `nginx:1.27-alpine`, `tiendalocal-api-1` con imagen `tiendalocal-api:1.0` en Node.js/Express en el puerto interno `3000`, y `tiendalocal-db-1` con `postgres:17-alpine` en el puerto interno `5432`). Al desplegar la aplicación en AWS EC2 (`us-east-2`), exponer directamente la API o PostgreSQL hacia Internet incrementaría la superficie de ataque, permitiría intentos de conexión externa contra la base de datos y obligaría a la API de Node.js a atender tráfico público y archivos estáticos del frontend.

## Decisión
Se adopta **Nginx (`nginx:1.27-alpine`)** como único punto de entrada público en el puerto `80` (`PUERTO_WEB=80` en EC2, `8080` en desarrollo local) y se implementa aislamiento por capas mediante defensa en profundidad:

1. **Segmentación en tres redes Docker (`docker-compose.yml`):**
   * `tiendalocal_publica`: conecta el acceso HTTP externo hacia `tiendalocal-proxy-1` (`0.0.0.0:80->80/tcp`).
   * `tiendalocal_aplicacion`: comunica exclusivamente a `tiendalocal-proxy-1` con `tiendalocal-api-1` (`3000/tcp`).
   * `tiendalocal_datos`: comunica exclusivamente a `tiendalocal-api-1` con `tiendalocal-db-1` (`5432/tcp`), sin `ports:` publicados en el host y sin conexión desde `proxy` ni salida directa de `api` a Internet.
2. **Firewall perimetral en AWS (`sg-tiendalocal-web`):** únicamente permite tráfico entrante `TCP 80` desde `0.0.0.0/0` y `TCP 22` (SSH) desde la IP del administrador (`/32`), bloqueando por defecto `3000` y `5432`.

Esta decisión fue validada en pruebas locales (`docker compose port api 3000` → `:0`, `docker compose port db 5432` → `:0`, `proxy` sin resolución hacia `db` → `nc: bad address 'db'`, `api` sin salida externa → `wget: bad address 'example.com'`) y en AWS EC2 (`curl http://<IP>/api/health` → `200 OK`, mientras `:3000` y `:5432` devuelven *timeout* / `False`).

## Alternativas descartadas
1. **Exponer Node.js/Express directamente en el puerto 80 y publicar PostgreSQL en el puerto 5432 del host EC2:** Descartada porque viola el principio de mínimo privilegio, expone la base de datos directamente a Internet (incumpliendo `RNF-03`) y sobrecarga el proceso de Express con el servicio de archivos estáticos y conexiones públicas.
2. **Colocar un AWS Application Load Balancer (ALB) frente a la instancia EC2:** Descartada para el Hito 1 porque un ALB añade un costo fijo cercano a `$16–$20 USD/mes` más consumo por LCU, superando el presupuesto mensual definido para el entorno académico en una sola instancia.

## RNF que la justifica
* **RNF-03 (Seguridad — Aislamiento de red):** exige `0` puertos internos (`3000` y `5432`) expuestos a Internet, dejando únicamente el puerto `80` público y el `22` restringido.
* **RNF-08 (Costo operativo en nube):** evita el sobrecosto mensual de un balanceador gestionado manteniendo el gasto dentro del umbral de `<= $10.00 USD/mes` (`<= $2.00 USD/mes` en uso académico intermitente).

## Evento que obligaría a revertirla
Si la carga real supera la capacidad de una sola instancia `t3.micro` (superando `p95 > 300 ms` de forma sostenida bajo más de 20 usuarios concurrentes) y se requiere escalar horizontalmente con múltiples instancias EC2 en un *Auto Scaling Group* o terminar HTTPS con certificados gestionados en AWS Certificate Manager (ACM), se reemplazará Nginx como borde único por un **AWS Application Load Balancer (ALB)**.
