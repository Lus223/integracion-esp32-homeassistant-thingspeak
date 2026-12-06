
# Monitoreo Ultrasónico IoT

## Descripción del proyecto

Este proyecto consiste en el desarrollo de un sistema IoT para medir distancias y detectar la proximidad de objetos mediante un sensor ultrasónico. La información obtenida se visualiza en tiempo real mediante Home Assistant y se almacena en la nube utilizando ThingSpeak.

## Objetivo general

Implementar un sistema de monitoreo IoT que permita medir distancias, detectar objetos y almacenar los datos obtenidos para su posterior visualización y análisis.

## Objetivos específicos

- Realizar la medición de distancia mediante un sensor ultrasónico.
- Programar el ESP32 utilizando ESPHome.
- Visualizar las variables mediante Home Assistant.
- Enviar automáticamente los datos a ThingSpeak.
- Analizar el comportamiento del sistema mediante gráficas históricas.

## Materiales utilizados

- ESP32.
- Sensor ultrasónico.
- Cables de conexión.
- Cable USB.
- Computador.
- Conexión WiFi.

## Plataformas utilizadas

| Plataforma | Función |
|---|---|
| ESPHome | Programación del ESP32 y adquisición de datos. |
| Home Assistant | Monitoreo y visualización en tiempo real. |
| ThingSpeak | Almacenamiento de datos en la nube. |
| GitHub | Documentación y almacenamiento del código. |

## Arquitectura del sistema

Sensor ultrasónico → ESP32 → ESPHome → Home Assistant → ThingSpeak.

## Funcionamiento

El sensor ultrasónico realiza mediciones de distancia mediante la emisión y recepción de ondas ultrasónicas. El ESP32 procesa la información y determina si existe un objeto dentro del rango de proximidad establecido.

El sistema maneja dos variables principales:

- **Distancia:** valor medido en centímetros.
- **Proximidad:** variable representada mediante los valores 0 y 1.

Donde:

- 0: No se detecta un objeto cercano.
- 1: Se detecta un objeto cercano.

## Monitoreo en tiempo real

Se desarrolló un dashboard en Home Assistant que permite visualizar la distancia medida, el estado de proximidad y el historial de ambas variables.

## Almacenamiento en la nube

Se configuró una automatización en Home Assistant para enviar los datos a ThingSpeak cada 20 segundos mediante una solicitud HTTP.

El canal de ThingSpeak contiene dos campos:

- Field 1: Distancia (cm).
- Field 2: Proximidad (0 o 1).

## Ejemplo del payload HTTP POST

Home Assistant envía los datos a ThingSpeak mediante solicitudes HTTP POST cada 20 segundos.

Ejemplo del payload:

`field1=12.5&field2=1`

- Field 1: Distancia medida en centímetros.
- Field 2: Estado de proximidad (0: sin detección, 1: con detección).

En este ejemplo, el sensor registra una distancia de 12.5 cm y detecta la presencia de un objeto.

La API Key se administra mediante secrets.yaml y no se publica en el repositorio.

## Resultados

Durante las pruebas realizadas se observaron cambios en las mediciones al acercar y retirar objetos del sensor. Estos cambios se reflejaron en los indicadores de Home Assistant y en las gráficas de ThingSpeak.

## Evidencias

En esta sección se incluirán las capturas del montaje, la configuración, el dashboard y las pruebas de funcionamiento.

## Conclusiones

- Se logró implementar un sistema IoT para la medición de distancia y detección de objetos.
- La integración de ESPHome y Home Assistant permitió visualizar las variables en tiempo real.
- ThingSpeak permitió almacenar los datos en la nube y consultar su comportamiento histórico.
- El proyecto permitió aplicar conceptos de sensores, comunicación inalámbrica, automatización e Internet de las Cosas.

## Seguridad

Por motivos de seguridad, las contraseñas y claves API no se incluyen en este repositorio.

## Organización del repositorio

- [ESPHome](./ESPHome): Código fuente del ESP32 y configuración del sensor ultrasónico.
- [Home Assistant](./HOME_ASSISTANT): Archivos de configuración, automatización y comunicación HTTP POST.
- [ThingSpeak](./THINGSPEAK): Documentación del canal y almacenamiento de datos en la nube.
- [Evidencias](./evidencias): Montaje físico, diagrama de conexiones, pruebas de funcionamiento y gráficas del sistema.
