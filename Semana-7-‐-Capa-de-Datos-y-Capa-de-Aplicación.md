# Sistema IoT de Alerta Temprana Comunitario  
## Capa de Datos y Capa de Aplicación

Este documento describe el diseño de la capa de datos y la capa de aplicación del Sistema de Alerta Temprana Comunitario (SATC) para el monitoreo de crecientes en la cuenca de la quebrada Manizales.

El sistema integra estaciones IoT que recolectan datos hidrológicos y ambientales, los transmite hacia un gateway mediante LoRaWAN y posteriormente hacia los servicios centrales SATC utilizando MQTT y servicios web.

---

# 1. Capa de Datos

La capa de datos se encarga de almacenar, procesar y gestionar la información generada por los dispositivos IoT y por los reportes comunitarios.

## 1.1 Tipos de datos recolectados

El sistema recolecta tres tipos principales de datos.

### Datos de sensores

| Variable | Descripción |
|---|---|
Nivel de agua | Altura del nivel del cauce detectado por sensor ultrasónico |
Precipitación | Cantidad de lluvia registrada por el pluviómetro |
Nivel de alerta | Estado del sistema (Normal, Amarillo, Naranja, Rojo) |
Batería | Porcentaje de carga del dispositivo |
Estado del sensor | Indicadores de salud del sistema |

### Datos comunitarios

| Variable | Descripción |
|---|---|
Observación visual | Validación manual del nivel de agua |
Usuario | Identificación del observador |
Fecha y hora | Momento del registro |

### Datos del sistema

| Variable | Descripción |
|---|---|
ID estación | Identificador único del nodo |
Ubicación | Coordenadas geográficas |
Estado de conectividad | Calidad de conexión del dispositivo |
Eventos | Alarmas o cambios de estado |

---

## 1.2 Modelo de almacenamiento

Los datos recolectados por las estaciones se almacenan en una base de datos central del SATC.

Se recomienda un modelo híbrido:

| Tipo de base de datos | Uso |
|---|---|
Base de datos de series de tiempo | almacenamiento de telemetría |
Base de datos relacional | usuarios, estaciones, eventos |
Almacenamiento de logs | auditoría y mantenimiento |

Este modelo permite analizar tendencias históricas y facilitar la toma de decisiones.

---

## 1.3 Flujo de datos

El flujo de información dentro del sistema es el siguiente:


Este flujo permite integrar los datos comunitarios con el sistema institucional de monitoreo.

---

# 2. Capa de Aplicación (Lógica)

La capa de aplicación implementa la lógica de negocio del sistema.

## 2.1 Procesamiento de eventos

El sistema ejecuta los siguientes procesos:

| Proceso | Descripción |
|---|---|
Ingesta de datos | recepción de telemetría desde estaciones |
Validación | verificación de integridad y formato |
Evaluación de umbrales | comparación con niveles críticos |
Generación de alertas | activación de alarmas locales y notificaciones |
Registro histórico | almacenamiento de eventos |

---

## 2.2 Evaluación de alertas

El sistema clasifica el riesgo en cuatro niveles.

| Nivel | Descripción | Acción |
|---|---|---|
Normal | condiciones seguras | monitoreo continuo |
Amarillo | incremento del nivel del agua | alerta preventiva |
Naranja | riesgo significativo | preparación de evacuación |
Rojo | riesgo inminente | evacuación inmediata |

Cuando se detecta un nivel naranja o rojo se envían notificaciones comunitarias.

---

## 2.3 Servicios de la aplicación

La plataforma ofrece los siguientes servicios:

- Visualización de datos en tiempo real
- Historial de niveles del agua
- Gestión de estaciones IoT
- Gestión de usuarios comunitarios
- Sistema de notificaciones

---

# 3. Visualización

El tablero de control incluye ayudas visuales que permiten interpretar rápidamente el estado de la quebrada.

## Visualización 1: Gráfica de nivel del agua

La primera visualización es una gráfica temporal del nivel del agua.

### Descripción

- Eje X: tiempo
- Eje Y: nivel del agua en centímetros
- Líneas de referencia: umbrales amarillo, naranja y rojo

### Decisiones que soporta

Esta gráfica permite identificar tendencias de crecimiento del nivel del agua y anticipar posibles crecientes.

### Datos que informan la decisión

- Nivel del agua
- Precipitación
- Historial de mediciones

### Usuarios que toman la decisión

- Comunidad local
- Operadores del SATC
- Autoridades municipales

---

## Visualización 2: Mapa de estaciones

La segunda visualización es un mapa interactivo con las estaciones de monitoreo.

### Descripción

Cada estación se representa con un marcador de color:

| Color | Estado |
|---|---|
Verde | Normal |
Amarillo | Advertencia |
Naranja | Riesgo alto |
Rojo | Emergencia |

### Decisiones que soporta

Permite identificar rápidamente qué zonas presentan mayor riesgo.

### Datos utilizados

- Ubicación de estaciones
- Nivel de alerta
- Estado del sensor

### Usuarios que toman decisiones

- Autoridades de gestión del riesgo
- Comunidad local
- Equipos de respuesta

---

# 4. Mockup del tablero de control

El tablero de control integra las visualizaciones principales del sistema.

## Componentes del tablero

El tablero incluye los siguientes elementos:

1. Mapa de estaciones IoT
2. Gráfica temporal de nivel del agua
3. Panel de alertas activas
4. Estado de dispositivos


---

# 5. Explicación del diseño del tablero

El diseño del tablero se basa en principios de buenas prácticas de visualización de datos.

### Principio de simplicidad

Se utilizan colores y gráficos simples que permiten interpretar rápidamente el estado del sistema.

### Jerarquía visual

La información más crítica (alertas y niveles de agua) se ubica en las secciones principales del tablero.

### Codificación por color

Se emplea un esquema de colores consistente con los niveles de alerta utilizados por los sistemas de gestión del riesgo.

### Interpretación rápida

El tablero permite a los usuarios identificar rápidamente:

- estaciones con riesgo
- evolución del nivel del agua
- eventos recientes

---

# 6. Uso de computación de borde / niebla

El sistema utiliza computación de borde para mejorar la resiliencia y reducir la latencia.

## Computación de borde

Las estaciones IoT ejecutan procesamiento local para:

- lectura de sensores
- filtrado de datos
- evaluación de umbrales
- activación de alarmas locales

Esto permite que las alertas se generen incluso si la conexión de red falla.

---

## Computación de niebla

El gateway comunitario realiza procesamiento adicional:

- agregación de datos
- gestión de mensajes MQTT
- almacenamiento temporal
- envío de información al SATC

---

## Justificación

El uso de edge/fog computing permite:

- reducir latencia en alertas
- mejorar resiliencia ante fallas de red
- disminuir tráfico hacia la nube
- garantizar operación en zonas rurales

---

# 7. Actualización del Canvas IoT

El Canvas IoT sintetiza las decisiones del sistema.

### Interesados

- Comunidad de Maltería, Juanchito y Verdum
- Alcaldía de Manizales
- Operadores SATI
- Equipos de respuesta

### Dispositivos

- sensores ultrasónicos
- pluviómetros
- miras limnimétricas
- estaciones IoT

### Red

- LoRaWAN para comunicación de sensores
- 4G/LTE para conexión con SATC

### Sesión

- MQTT como protocolo de comunicación

### Datos

- almacenamiento de telemetría
- registros de eventos
- validación comunitaria

### Aplicación

- tablero de control
- visualización de datos
- sistema de alertas

---

# 8. Video de presentación

El video describe las decisiones de diseño del sistema IoT utilizando el Canvas como guía.

## Contenido del video

1. Introducción del problema
2. Interesados y requisitos
3. Arquitectura del sistema
4. Diseño de las capas IoT
5. Explicación del tablero de control

