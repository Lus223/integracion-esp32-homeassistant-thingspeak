
# Evidencias del proyecto

En esta sección se presentan las evidencias del montaje, configuración y funcionamiento del sistema de monitoreo ultrasónico IoT, utilizando ESP32, ESPHome, Home Assistant y ThingSpeak.

## 1. Montaje físico y diagrama de conexiones

Conexión del sensor ultrasónico Parallax PING))) 28015 con el ESP32, utilizando el GPIO25 para la comunicación con el sensor.

![Montaje físico y conexiones](Conexiones_y_montaje_original.png)

## 2. Comunicación HTTP POST

Configuración del archivo rest_command.yaml de Home Assistant para realizar solicitudes HTTP POST hacia la plataforma ThingSpeak.

La clave de acceso a la API se referencia mediante el archivo secrets.yaml para proteger las credenciales.

![Configuración HTTP POST](03b_rest_command_configuration.png)

## 3. Automatización del envío de datos

Configuración de una automatización en Home Assistant que ejecuta el envío de las mediciones hacia ThingSpeak cada 20 segundos.

![Automatización](Automatización_envio_ThingSpeak.png)

## 4. Monitoreo en tiempo real con detección

Visualización de la distancia medida por el sensor y del estado de proximidad cuando se detecta un objeto.

El valor 1 representa la detección de un objeto dentro del umbral establecido.

![Dashboard con detección](Dashboard_Home_Assistant_Con_Detección.png)

## 5. Monitoreo en tiempo real sin detección

Visualización del sistema cuando no se detecta un objeto dentro del umbral establecido, representado mediante el valor 0.

![Dashboard sin detección](Dashboard_Home_Assistant_Sin_Detección.png)

## 6. Almacenamiento y visualización en la nube

Registro de las mediciones en ThingSpeak mediante dos campos:

- Field 1: distancia medida en centímetros.
- Field 2: estado de proximidad (0 o 1).

La evidencia muestra 320 registros almacenados y las variaciones de las mediciones a lo largo del tiempo.

![Gráficas ThingSpeak](ThingSpeak_Monitoreo_Distancia_Proximidad.png)

## 7. Resultados obtenidos

Las evidencias muestran la adquisición de datos mediante el sensor ultrasónico, su visualización en Home Assistant y su almacenamiento en ThingSpeak mediante comunicación HTTP POST automatizada.

## 8. Configuración del canal ThingSpeak

Configuración del canal utilizado para el almacenamiento de datos en la nube, donde se habilitaron dos campos para registrar la distancia en centímetros y el estado de proximidad (0 o 1).

![Configuración del canal ThingSpeak](ThingSpeak_Configuracion_Canal.png)
