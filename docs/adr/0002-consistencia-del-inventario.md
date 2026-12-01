# ADR-0002: Actualizar inventario en una transacción

- **Estado:** Aceptada
- **Fecha:** 2026-11-28
- **Reto del proyecto:** evitar vender unidades que ya no están disponibles
- **RNF relacionado:** RNF-01 (respuesta de la operación de compra)

## Contexto

El catálogo puede quedar desactualizado mientras varios usuarios consultan productos. La existencia real debe validarse al confirmar el pedido, sin confiar en una copia del catálogo.

## Decisión

La API aplica el cambio de inventario en PostgreSQL dentro de una transacción y crea el registro del pedido antes de confirmar. En modo `descontar`, el `UPDATE` solo modifica una fila con `cantidad > 0`; si no hay unidades, la API responde con conflicto y no registra el pedido. La respuesta del sistema de pago se plantea como trabajo asíncrono en el contexto del proyecto; la integración con una pasarela no está implementada en el código actual.

## Alternativas descartadas

- Descontar en el navegador: el cliente puede enviar datos viejos o manipulados y dos compras concurrentes pueden sobrepasar el inventario.
- Leer el stock y actualizarlo en consultas separadas sin transacción: permite que ambas solicitudes observen la misma cantidad disponible.
- Esperar la respuesta de una pasarela de pago dentro de la solicitud web: prolonga la espera del cliente y acopla la compra al tiempo de respuesta del proveedor.

## Consecuencias

PostgreSQL es la fuente de verdad del inventario. La implementación evita descuentos por debajo de cero; la integración asíncrona de pagos y su recuperación quedan fuera del alcance actual.

## Reversión

Revisar la decisión si se cambia la base de datos o el flujo de inventario de modo que deje de ofrecer una actualización atómica con condición de disponibilidad. La sustitución debe conservar una garantía equivalente contra sobreventa.
