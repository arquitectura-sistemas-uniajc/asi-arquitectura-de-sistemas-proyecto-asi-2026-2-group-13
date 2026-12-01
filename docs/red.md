# Plan de red de TiendaLocal

Este plan resume lo visible en la captura del mapa de VPC del 28 de noviembre y el aislamiento implementado en Docker Compose. Los destinos concretos de las tablas de rutas y las reglas de AWS Security Group deben contrastarse con la consola antes de declarar el diagrama como configuración actual.

## Topología observada

- Región: `us-east-2`, zona `us-east-2a`.
- VPC: `tiendalocal-vpc`, CIDR `10.0.0.0/16`.
- Subred pública: `tiendalocal-subnet-public1-us-east-2a`.
- Subred privada: `tiendalocal-subnet-private1-us-east-2a`.
- Mapa de recursos: tres tablas de rutas, Internet Gateway `tiendalocal-igw` y VPC endpoint `tiendalocal-vpce-s3`.
- En EC2, el proxy Nginx es el punto de entrada. La API y PostgreSQL se mantienen sin puertos publicados por Compose.

## Reglas de comunicación

| Origen | Destino | Protocolo / puerto | Regla | Justificación |
|---|---|---|---|---|
| Internet | IP pública EC2 / Nginx | TCP 80 (HTTP) | Entrada requerida; el origen exacto del Security Group se debe confirmar | Permite abrir la aplicación web. |
| IP del administrador | IP pública EC2 / SSH | TCP 22 | Restringir al CIDR del administrador; valor pendiente de confirmar | Administración remota de la instancia. |
| Nginx | API | HTTP TCP 3000 en red Docker interna | Permitida en Compose; sin `ports:` público | El proxy enruta las solicitudes `/api/`. |
| API | PostgreSQL | PostgreSQL TCP 5432 en red Docker `datos` | Permitida en Compose; sin `ports:` público | La API lee y actualiza los datos del sistema. |
| Internet | API / PostgreSQL | TCP 3000 / 5432 | Denegada; las capturas registran timeout | Impide el acceso directo a servicios internos. |
| EC2 / contenedores | S3 | Según el endpoint observado | Revisar tabla de rutas y política del endpoint | La captura de VPC muestra un endpoint S3; su uso y alcance requieren verificación. |

## Rutas pendientes de comprobación

El resource map muestra las tablas pública y privada, pero la captura no permite leer todos sus destinos. Antes de entregar, confirmar en AWS:

1. Ruta local de `10.0.0.0/16` en ambas subredes.
2. Ruta `0.0.0.0/0` de la subred pública hacia `tiendalocal-igw`.
3. Rutas efectivas de la subred privada y destino del endpoint S3.
4. Reglas de entrada y salida del Security Group asociado a EC2.

Las reglas de Docker Compose describen redes de contenedores; no sustituyen la tabla de rutas ni el Security Group de AWS.
