# Estación Meteorológica - Guía del Proyecto

## 1) Descripción general

Este repositorio contiene el código de una estación meteorológica basada en Arduino, dividida en dos sketches principales:

- `Estacion_arduino/Estacion_arduino.ino`: lectura de sensores, visualización en LCD y envío de datos por puerto serie.
- `Modulo_Wifi/Modulo_Wifi.ino`: recepción por serie y envío HTTP al servidor por Wi-Fi.

La arquitectura está separada en **módulo de adquisición** (Arduino principal) y **módulo de conectividad** (ESP8266).

## 2) Estructura de carpetas

```text
ArduinoCode/
|-- Estacion_arduino/
|   `-- Estacion_arduino.ino
|-- Modulo_Wifi/
|   `-- Modulo_Wifi.ino
`-- libraries/
    |-- ADXL345, L3G4200D, BMP085, HMC5883L, HTU21D, ML8511, etc.
    `-- (incluye librerías locales y dependencias con ejemplos)
```

### Carpeta `Estacion_arduino/`

Contiene el sketch principal de la estación. Sus responsabilidades son:

- Inicializar sensores y buses (I2C, entradas analógicas, LCD).
- Capturar datos ambientales periódicamente.
- Mostrar datos en una pantalla LCD I2C por páginas (con botón).
- Enviar una trama de datos por `Serial1` para el módulo Wi-Fi.

### Carpeta `Modulo_Wifi/`

Contiene el sketch del módulo de red (ESP8266). Sus responsabilidades son:

- Conectarse a una red Wi-Fi.
- Leer por puerto serie la cadena enviada por el Arduino principal.
- Construir una solicitud HTTP GET al servidor.
- Reportar por serie el estado de la solicitud y la respuesta.

### Carpeta `libraries/`

Incluye un conjunto amplio de librerías de Arduino, entre ellas:

- Librerías usadas por el sketch principal.
- Otras librerías auxiliares con ejemplos y variantes.

Esto permite compilar el proyecto sin depender completamente del gestor de librerías global del IDE.

## 3) Sensores y variables medidas

Según el código de `Estacion_arduino.ino`, se manejan estas variables principales:

- Temperatura y humedad (HTU21D).
- Intensidad de luz (LDR).
- Precipitación/lluvia (sensor analógico en A2).
- Calidad de aire / CO2 estimado (entrada analógica A6 con offset `co2Zero`).
- Gases (MQ-9).
- Radiación UV (ML8511).
- Presión atmosférica (BMP085).
- También existen funciones para acelerómetro, giroscopio y magnetómetro (GY-801), aunque no se imprimen de forma continua en el flujo principal.

## 4) Flujo de funcionamiento

1. `Estacion_arduino` inicializa sensores y puertos serie.
2. En cada ciclo:
   - Lee sensores.
   - Muestra páginas en LCD según el botón.
   - Construye una cadena tipo `clave=valor&clave=valor...`.
   - Envía la cadena por `Serial1` cuando la condición de pin lo permite.
3. `Modulo_Wifi` recibe la cadena por `Serial`.
4. `Modulo_Wifi` realiza una petición GET al servidor:
   - Base: `http://<host>/<ruta>/test_date.php`
   - Query string: datos recibidos por serie.
5. El servidor recibe y procesa las mediciones.

## 5) Dependencias principales detectadas

En `Estacion_arduino.ino`:

- `Wire.h`
- `LiquidCrystal_I2C.h`
- `I2Cdev.h`
- `ADXL345.h`
- `L3G4200D.h`
- `BMP085.h`
- `HMC5883L.h`
- `ML8511.h`
- `HTU21D.h`

En `Modulo_Wifi.ino`:

- `ESP8266WiFi.h`
- `ESP8266HTTPClient.h`

## 6) Cómo compilar y cargar

### Opción A: Arduino IDE

1. Abrir `Estacion_arduino/Estacion_arduino.ino`.
2. Seleccionar la placa del controlador principal (Arduino correspondiente).
3. Verificar que las librerías requeridas estén disponibles.
4. Compilar y cargar.

Después:

1. Abrir `Modulo_Wifi/Modulo_Wifi.ino`.
2. Seleccionar placa ESP8266 adecuada.
3. Configurar SSID, contraseña y URL del servidor.
4. Compilar y cargar.

### Opción B: Arduino CLI (referencia)

```bash
arduino-cli compile --fqbn <FQBN_ARDUINO> Estacion_arduino
arduino-cli compile --fqbn <FQBN_ESP8266> Modulo_Wifi
```

## 7) Recomendaciones de documentación y mantenimiento

- Unificar convenciones de nombres (`camelCase` o `snake_case`) para variables y funciones.
- Mover credenciales Wi-Fi y URL a un archivo de configuración no versionado.
- Añadir un diagrama de cableado (pines Arduino -> sensores).
- Documentar tabla de pines definitiva con voltajes y alimentación.
- Incluir formato esperado de los datos en servidor (parámetros GET y tipos).

## 8) Estado actual del proyecto

El proyecto está estructurado para prototipo funcional de adquisición y transmisión de datos ambientales. La composición por módulos facilita evolucionar cada parte por separado:

- Hardware/sensado en `Estacion_arduino`.
- Conectividad/red en `Modulo_Wifi`.
- Dependencias encapsuladas en `libraries`.
