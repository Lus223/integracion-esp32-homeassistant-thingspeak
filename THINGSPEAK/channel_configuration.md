# Configuración del canal de ThingSpeak

## Información del canal

- Nombre: Monitoreo Ultrasónico IoT
- Plataforma: ThingSpeak
- Protocolo de comunicación: HTTP
- Método de envío: POST
- Frecuencia de actualización: cada 20 segundos.

## Campos del canal

- Field 1: Distancia (cm).
- Field 2: Proximidad (0 o 1).

## Interpretación de los datos

- 0: No se detecta un objeto dentro del rango de proximidad establecido.
- 1: Se detecta un objeto dentro del rango establecido.

## Comunicación con Home Assistant

El envío de datos se realiza automáticamente mediante una solicitud HTTP POST a la siguiente dirección:

https://api.thingspeak.com/update

## Seguridad

La clave de escritura API se almacena en el archivo secrets.yaml de Home Assistant y no se publica en el repositorio.

## Visualización

ThingSpeak permite almacenar los datos en la nube y visualizar el comportamiento de la distancia y la detección de objetos mediante gráficas históricas.

## Información de acceso al canal

- Channel ID: 3610205
- Plataforma: ThingSpeak
- Enlace: https://thingspeak.mathworks.com/channels/3610205

Las credenciales de acceso se mantienen protegidas y no se publican en el repositorio.
