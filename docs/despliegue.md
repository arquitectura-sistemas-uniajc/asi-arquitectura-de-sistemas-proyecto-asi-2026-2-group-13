# Despliegue en AWS

> Evidencia recopilada el 28 de noviembre de 2026. Confirma el estado actual de AWS y actualiza las capturas antes de la entrega del 1 de diciembre.

- **Región observada:** `us-east-2` (Ohio)
- **Fecha de la evidencia:** 2026-11-28
- **Recursos visibles:** VPC `tiendalocal-vpc`; subredes pública y privada en `us-east-2a`; una instancia EC2. La captura de EC2 indica 0 instancias en ejecución de 1 instancia total.
- **Estado actual al entregar:** pendiente de nueva comprobación

## Arquitectura de despliegue

El diagrama debe estar en [`arquitectura/despliegue.drawio`](arquitectura/despliegue.drawio) y su PNG en [`arquitectura/despliegue.png`](arquitectura/despliegue.png). Las capturas existentes muestran el mapa de recursos de VPC y la aplicación funcionando.

## VPC y subredes

La captura de mapa identifica `tiendalocal-vpc`, CIDR `10.0.0.0/16`, dos subredes (`tiendalocal-subnet-public1-us-east-2a` y `tiendalocal-subnet-private1-us-east-2a`), tres tablas de rutas y conexiones a `tiendalocal-igw` y `tiendalocal-vpce-s3`. Adjuntar una captura legible de las rutas y reglas de seguridad para completar sus destinos y orígenes.

## Grupo de seguridad

| Tipo | Puerto | Origen observado/configurado | Justificación y evidencia |
|---|---:|---|---|
| HTTP | 80 | Pendiente de confirmar en la regla del grupo de seguridad | La aplicación respondió en la IP pública; captura 04 y prueba `/api/health` en captura 05. |
| SSH | 22 | Pendiente de confirmar; debe ser la IP del administrador | La captura disponible no muestra las reglas del grupo de seguridad. |

## Prueba de aislamiento

| Prueba observada | Resultado esperado | Resultado en captura | Evidencia |
|---|---|---|---|
| `curl -i http://18.119.118.249/api/health` | HTTP 200 | HTTP 200; JSON `estado: ok` | [Aislamiento nube](Evidencias/05-aislamiento-nube.PNG) |
| `curl -m 5 http://18.119.118.249:3000/api/health` | Timeout | Conexión agotó el tiempo de espera | [Aislamiento nube](Evidencias/05-aislamiento-nube.PNG) |
| `curl -m 5 telnet://18.119.118.249:5432` | Timeout (el checklist solicita también `Test-NetConnection`) | Conexión agotó el tiempo de espera | [Aislamiento nube](Evidencias/05-aislamiento-nube.PNG) |

La captura demuestra la prueba de puerto 5432 con `curl` en modo telnet; falta añadir la comprobación solicitada `Test-NetConnection <IP> -Port 5432` si se vuelve a encender la instancia.

## Evidencia

- Mapa de la VPC y sus recursos: [resource map](Evidencias/03-vpc-resource-map.PNG)
- Aplicación respondiendo en AWS: [aplicación EC2](Evidencias/04-aplicacion-ec2.PNG)
- Pruebas de salud y aislamiento: [aislamiento nube](Evidencias/05-aislamiento-nube.PNG)
- Panel EC2 al momento de la captura (1 instancia total, 0 en ejecución): [estado EC2](Evidencias/06-recursos-eliminados-EC2.PNG)

## Costo

El límite objetivo definido en [RNF-08](rnf.md) es USD 10 al mes (USD 2 en uso académico intermitente). **Costo acumulado y proyección mensual: pendientes de AWS Billing.** La captura del panel EC2 no muestra la factura ni el gasto acumulado.
