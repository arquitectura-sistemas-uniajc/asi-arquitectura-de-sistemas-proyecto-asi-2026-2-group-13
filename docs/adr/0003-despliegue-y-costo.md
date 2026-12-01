# ADR-0003: Desplegar en una EC2 y detenerla fuera de uso

- **Estado:** Aceptada
- **Fecha:** 2026-11-28
- **RNF relacionado:** RNF-07 (despliegue reproducible) y RNF-08 (costo)

## Contexto

El hito requiere demostrar la aplicación en AWS con presupuesto académico limitado. El manual del proyecto define una instancia EC2 pequeña y Docker Compose; las capturas del 28 de noviembre muestran la aplicación respondiendo en una IP pública y una instancia en la región `us-east-2`.

## Decisión

Desplegar los contenedores del proyecto en una instancia EC2 `t3.micro` mediante Docker Compose. Detener la instancia fuera de las sesiones de trabajo y conservar la VPC para la siguiente clase. La captura disponible muestra cero instancias en ejecución de una instancia total; el estado actual debe volver a comprobarse antes de entregar.

## Alternativas descartadas

- Mantener la instancia encendida continuamente: consume presupuesto aunque no haya actividad académica.
- Añadir NAT Gateway: facilita salida a Internet desde subredes privadas, pero introduce un costo que no se justifica para el despliegue de este hito.
- Usar una plataforma administrada: agrega servicios y configuración que no son necesarios para demostrar el flujo de red requerido.

## Consecuencias

El costo depende de las horas de ejecución y de los recursos persistentes. No se registra aquí un costo mensual real porque no se adjuntó la lectura de AWS Billing. La automatización de backups tampoco aparece en `user-data.sh` y requiere documentación e implementación para poder reclamar el RPO indicado.

## Reversión

Revisar esta decisión si las pruebas demuestran que la instancia única no alcanza los objetivos de disponibilidad o rendimiento, o si Billing supera el límite del RNF-08. Comparar alternativas con costos y evidencia antes de cambiar el despliegue.
