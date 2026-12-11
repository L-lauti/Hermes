# Hermes: asistente de voz y hogar conectado

Proyecto propio que combina firmware para ESP32-S3, un servidor Linux y software en Python.

## Panel para tablet
![Panel de la casa con clima, escenas y música](dashboard.png)

Clima, escenas y control de Spotify, junto con integración con Home Assistant.

## Centro de control
![Mapa de arquitectura y estado del sistema](centro-de-control.png)

Estado en vivo de los servicios, con un modelo Qwen local sobre llama.cpp.
El satélite figura en espera porque todavía falta validarlo en hardware.

## Firmware del satélite de voz (en desarrollo)
> Compilado y probado en PC; pendiente de validar en hardware.

- C con ESP-IDF y FreeRTOS, con tareas repartidas entre los dos núcleos.
- Audio por I²S con filtrado FIR y cola sin bloqueos.
- Integración con el procesador de audio XMOS XVF3800 por I²C.
- Control de motor paso a paso (28BYJ-48 + ULN2003) con sensor Hall, para orientar la base según la dirección de la voz.
- Wi-Fi, WebSocket sobre TLS con verificación de huella y reconexión con espera creciente.
- Configuración en NVS y particiones preparadas para OTA con rollback (actualización en diseño).
- Pruebas en PC con dobles de hardware y pruebas de punta a punta en laboratorio.

## Radar Wi-Fi
- Configuración con ESPHome, API cifrada y actualización OTA.

## Servidor Linux
- Asistente de voz y automatización del hogar en Python.
- Reconocimiento de voz con Whisper.
- Actualización remota por SSH, con pruebas previas y respaldo.
- Infraestructura de certificados (PKI) local, con firmante separado para la clave de la autoridad certificadora.

## Calidad
- Más de 1400 pruebas automáticas del núcleo.
- Control de versiones con Git.

El código fuente es privado. Todos los derechos reservados. | Copyright ©

