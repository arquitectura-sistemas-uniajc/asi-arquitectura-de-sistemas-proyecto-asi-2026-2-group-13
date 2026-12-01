# ADR-0003: Control transaccional de inventario y compras en PostgreSQL (Reto del proyecto)

* **Estado:** Aceptada
* **Fecha:** 2026-11-28
* **Autores:** Santiago López Ramírez (`@slopezruni`), Nicol Segovia, José Cárdenas

## Contexto
El reto central de **TiendaLocal** —resumido en su propuesta de valor *"Las tiendas del barrio, con inventario que no se vende dos veces"*— es garantizar la integridad del stock en pequeños comercios cuando varios compradores intentan adquirir el mismo producto (por ejemplo, *Café de Nariño 500 g*, *Arepas de maíz x10* o *Mochila tejida*) al mismo tiempo. Sin control de concurrencia en la base de datos, dos peticiones `POST /api/pedidos` simultáneas leerían el mismo saldo de unidades disponibles y confirmarían ambas compras, causando **sobreventa (stock negativo)** e inconsistencias entre los pedidos registrados y el inventario físico de la tienda.

## Decisión
Se establece **PostgreSQL 17 (`tiendalocal-db-1`)** como única fuente de verdad transaccional para la validación y descuento de existencias, sin delegar la autorización de ventas al frontend ni a memorias volátiles de la API:

1. Cada compra en `POST /api/pedidos` se ejecuta dentro de una transacción ACID explícita (`BEGIN ... COMMIT / ROLLBACK`) desde el Servicio de Inventario y Compras de `tiendalocal-api-1`.
2. Antes de descontar unidades, se adquiere un bloqueo pesimista a nivel de fila (`SELECT stock FROM productos WHERE id = $1 FOR UPDATE`), serializando únicamente las compras concurrentes sobre ese producto específico sin bloquear el resto del catálogo.
3. Si hay unidades suficientes, se actualiza el stock y se inserta el pedido de manera atómica en la misma transacción; si el stock es insuficiente, se ejecuta `ROLLBACK` y la API responde con un error de negocio controlado (`4xx`).
4. A nivel de esquema (`src/db/init.sql`), se refuerza la consistencia con restricciones de integridad (`CHECK (stock >= 0)`) para impedir físicamente saldos negativos.

## Alternativas descartadas
1. **Controlar el stock únicamente en memoria de Node.js o en una caché Redis sin bloqueo transaccional en PostgreSQL:** Descartada porque el estado en memoria se pierde al reiniciar `tiendalocal-api-1`, falla ante condiciones de carrera si se despliegan dos o más réplicas de la API detrás de Nginx y permite autorizar ventas con datos desactualizados (en la evolución de C2 se descartó añadir Redis para el Hito 1 precisamente porque la caché no debe autorizar ventas).
2. **Encolar todas las compras en un broker asíncrono (RabbitMQ) antes de verificar y reservar existencias:** Descartada para el núcleo de compra del Hito 1 porque confirmaría la recepción de pedidos sin garantía real de stock disponible, generando cancelaciones posteriores, devoluciones y mayor complejidad operativa innecesaria para la carga actual.
3. **Bloquear toda la tabla de productos (`LOCK TABLE productos`) en cada compra:** Descartada porque serializaría compras de productos diferentes, degradando la latencia (`p95`) y el rendimiento (`req/s`) bajo concurrencia.

## RNF que la justifica
* **RNF-01 (Rendimiento — Latencia):** el bloqueo acotado a una sola fila (`FOR UPDATE`) evita contención global, permitiendo cumplir `p95 <= 300 ms` en `GET /api/productos` y `POST /api/pedidos` con 20 usuarios concurrentes en `t3.micro`.
* **RNF-02 (Rendimiento — Throughput):** mantiene `>= 30 req/s` con `0%` de errores `5xx`, manejando agotamiento de stock mediante respuestas `4xx` controladas.
* **RNF-06 (Recuperación ante desastres — RTO y RPO):** al concentrar pedidos e inventario en transacciones ACID dentro de PostgreSQL con volumen persistente (`tiendalocal_datos`), un respaldo `pg_dump` garantiza una restauración consistente sin desfases de stock dentro de `RTO <= 15 minutos`.

## Evento que obligaría a revertirla
Si TiendaLocal crece hacia campañas masivas (*ventas flash*) con cientos de compras simultáneas por segundo sobre un mismo producto de alta demanda y la espera por bloqueos de fila en PostgreSQL eleva la latencia sostenida por encima de `p95 > 300 ms` o provoca *timeouts* de transacción, se evolucionará hacia un esquema de **reserva temporal de stock con expiración (TTL)** desacoplado del cobro mediante una cola de tareas asíncrona (`RabbitMQ` + trabajador Node.js) y caché de lectura solo para consultas del catálogo.
