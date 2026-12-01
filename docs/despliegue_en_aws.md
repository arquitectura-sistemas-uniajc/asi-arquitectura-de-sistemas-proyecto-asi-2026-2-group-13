# Despliegue en AWS

- **Región:** `us-east-2` (US East — Ohio, zona `us-east-2a`)
- **Fecha del despliegue:** `2026-11-28` *(pruebas locales: `2026-11-25`)*
- **Recursos:** `tiendalocal-vpc` (`vpc-0d88bb1cb2cd179bd`, CIDR `10.0.0.0/16`), `tiendalocal-subnet-public1-us-east-2a`, `tiendalocal-subnet-private1-us-east-2a`, `tiendalocal-rtb-public`, `tiendalocal-rtb-private1-us-east-2a`, `tiendalocal-igw`, `tiendalocal-vpce-s3`, `sg-tiendalocal-web`, `tiendalocal-web` (`t3.micro`, Ubuntu 24.04 LTS, IP privada `10.0.7.44`)
- **Estado actual:** detenida / sin instancias en ejecución (la IP pública cambia cada vez que se enciende; durante las pruebas en EC2 la IPv4 pública asignada fue `18.119.118.249`)

## Arquitectura de despliegue

![Arquitectura de despliegue en AWS](arquitectura/despliegue.png)

> Archivo editable en draw.io: [docs/arquitectura/despliegue.drawio](arquitectura/despliegue.drawio).
> El despliegue corre sobre la instancia EC2 `tiendalocal-web` con Docker Compose levantando tres contenedores en redes aisladas (`tiendalocal_publica`, `tiendalocal_aplicacion` y `tiendalocal_datos`): `tiendalocal-proxy-1` (`nginx:1.27-alpine`, puerto `80:80` con `PUERTO_WEB=80`), `tiendalocal-api-1` (`tiendalocal-api:1.0`, Node.js/Express en puerto interno `3000`) y `tiendalocal-db-1` (`postgres:17-alpine` en puerto interno `5432` sin `ports:` publicados y con volumen persistente `tiendalocal_datos`).

## Grupo de seguridad (`sg-tiendalocal-web`)

| Tipo | Puerto | Origen | Justificación |
| :--- | :--- | :--- | :--- |
| HTTP | `80` | `0.0.0.0/0` | Permitir el acceso público de compradores y vendedores a TiendaLocal y a los endpoints `/api/*` únicamente a través del proxy reverso Nginx (`tiendalocal-proxy-1`). |
| SSH | `22` | IP del administrador (`/32`) | Permitir la administración remota por SSH y la transferencia de archivos (`scp`) usando la llave privada `.pem` restringida al equipo administrador. |

> **Aislamiento de puertos internos:** Los puertos `3000` (API Express) y `5432` (PostgreSQL) no tienen regla de entrada en `sg-tiendalocal-web` ni publicación de puertos en `docker-compose.yml`, cumpliendo `RNF-03`.

## Prueba de aislamiento

Pruebas ejecutadas desde un equipo externo (`DESKTOP-OJLIADV`) contra la IP pública `18.119.118.249` (contenedor API `7d25a5f1c672`):

| Prueba | Resultado esperado | Resultado obtenido | Captura |
| :--- | :--- | :--- | :--- |
| `curl -i http://18.119.118.249/api/health` | `200 OK` | `HTTP/1.1 200 OK` (`Server: nginx/1.27.5`, `X-Powered-By: Express`, `{"estado":"ok","contenedor":"7d25a5f1c672"}`) | ![Prueba health y aislamiento en nube](Evidencias/05-aislamiento-nube.PNG) |
| `curl -m 5 http://18.119.118.249:3000/api/health` | `timeout` | `curl: (28) Connection timed out after 5014 milliseconds` | ![Prueba puerto 3000 bloqueado](Evidencias/05-aislamiento-nube.PNG) |
| `curl -m 5 telnet://18.119.118.249:5432` *(equivalente a `Test-NetConnection 18.119.118.249 -Port 5432`)* | `False` / `timeout` | `curl: (28) Connection timed out after 5015 milliseconds` (puerto `5432` inaccesible desde Internet) | ![Prueba puerto 5432 bloqueado](Evidencias/05-aislamiento-nube.PNG) |

### Validación complementaria de aislamiento interno en Docker

Ejecutada en entorno local sobre el mismo `docker-compose.yml`:
- `curl -i http://localhost:8080/api/health` -> `HTTP/1.1 200 OK` (`{"estado":"ok","contenedor":"eb14ce68e2f7"}`).
- `curl -m 3 http://localhost:3000/api/health` -> `Failed to connect to localhost:3000`.
- `docker compose port api 3000` -> `:0` y `docker compose port db 5432` -> `:0` (sin puertos publicados en el host).
- `docker compose exec proxy nc -zv -w 3 db 5432` -> `nc: bad address 'db'` (`proxy` no tiene acceso a la base de datos).
- `docker compose exec api wget -qO- -T 5 https://example.com` -> `wget: bad address 'example.com'` (`api` no tiene salida directa a Internet).

![Pruebas de aislamiento interno en Docker](Evidencias/02-aislamiento-red.PNG)

## Evidencia

- **Resource map de la VPC (`tiendalocal-vpc`):**
  ![Resource map de la VPC](Evidencias/03-vpc-resource-map.PNG)
- **Aplicación TiendaLocal desplegada y operativa en EC2 (`http://18.119.118.249`):**
  ![Aplicación TiendaLocal en EC2](Evidencias/04-aplicacion-ec2.PNG)
- **Pruebas de aislamiento desde Internet hacia EC2 (`:80`, `:3000` y `:5432`):**
  ![Pruebas de aislamiento en la nube](Evidencias/05-aislamiento-nube.PNG)
- **Panel de EC2 sin instancias en ejecución (`Instances running: 0`) y créditos de la cuenta:**
  ![Panel EC2 sin instancias en ejecución](Evidencias/06-recursos-eliminados-EC2.PNG)
- **Estado de VPCs en la consola de AWS (`us-east-2`):**
  ![Estado de VPCs en AWS](Evidencias/06-recursos-eliminados-VPC.PNG)
- **Evidencias de puesta a punto y validación local previa al despliegue:**
  - Verificación de Docker (`29.9.3`), Docker Compose (`v5.7.1`) y Git (`2.56.1`):
    ![Puesta a punto Docker](Evidencias/00-puesta-a-punto-docker.png)
  - Aplicación funcionando en local (`http://localhost:8080`):
    ![Aplicación local](Evidencias/01-aplicacion-local.PNG)

## Costo

- **Cuenta AWS (`ASI-G03-TiendaLocal`):** En el panel de EC2 se registran **`$118.72 USD` en créditos disponibles** (143 días restantes, vigentes hasta el `2027-04-20`), por lo que el uso académico actual está cubierto por créditos. *(Confirmar en **Billing -> Bills**: `$0.00 USD` facturados / anotar el valor exacto si aparece cargo).*
- **Estimación mensual en `us-east-2`:**

| Escenario | Cómputo EC2 (`t3.micro`, $0.0104/h) | IPv4 pública activa ($0.005/h) | Disco EBS `gp3` (8 GB, $0.08/GB-mes) | Total estimado mensual |
| :--- | :--- | :--- | :--- | :--- |
| **Encendida 24/7 (730 h/mes)** | `$7.59 USD` | `$3.65 USD` | `$0.64 USD` | **`$11.88 USD/mes`** |
| **Uso académico intermitente (~15 h/mes encendida)** | `$0.16 USD` | `$0.08 USD` | `$0.64 USD` | **`$0.88 USD/mes`** |
| **Detenida todo el mes (0 h encendida)** | `$0.00 USD` | `$0.00 USD` | `$0.64 USD` | **`$0.64 USD/mes`** |

- **Comparación con `RNF-08` (Costo operativo en nube):** El requisito `RNF-08` establece un límite de **`<= $10.00 USD/mes`** (y **`<= $2.00 USD/mes`** en uso académico intermitente). Dejar la instancia encendida 24/7 superaría el umbral (`$11.88 USD/mes`), mientras que apagarla fuera de las sesiones de clase y pruebas proyecta **`$0.88 USD/mes`** (`$0.64 USD/mes` detenida), cumpliendo con amplio margen el RNF de costo.