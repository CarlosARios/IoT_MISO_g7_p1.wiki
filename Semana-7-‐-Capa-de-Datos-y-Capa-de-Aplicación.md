## Sistema de Alerta Temprana Comunitario (SATC)

Este documento describe el diseño de la **capa de datos** y la **capa de aplicación** del Sistema de Alerta Temprana Comunitario (SATC) para el monitoreo de crecientes en la cuenca de la quebrada Manizales.

El sistema integra estaciones IoT que recolectan datos hidrológicos y ambientales, los transmite hacia un gateway mediante **LoRaWAN** y posteriormente hacia los servicios centrales del sistema utilizando **MQTT y servicios web**.

---

# 1. Capa de Datos

La capa de datos se encarga de **almacenar, procesar y gestionar la información generada por los dispositivos IoT y por los reportes comunitarios**.

---

# 1.1 Tipos de datos recolectados

El sistema recolecta tres tipos principales de datos.

## Datos de sensores

| Variable | Descripción |
|---|---|
| Nivel de agua | Altura del nivel del cauce detectado por sensor ultrasónico |
| Precipitación | Cantidad de lluvia registrada por el pluviómetro |
| Nivel de alerta | Estado del sistema (Normal, Amarillo, Rojo) |
| Batería | Porcentaje de carga del dispositivo |
| Estado del sensor | Indicadores de salud del sistema |

---

## Datos comunitarios

| Variable | Descripción |
|---|---|
| Observación visual | Validación manual del nivel de agua |
| Usuario | Identificación del observador |
| Fecha y hora | Momento del registro |

---

## Datos del sistema

| Variable | Descripción |
|---|---|
| ID estación | Identificador único del nodo |
| Ubicación | Coordenadas geográficas |
| Estado de conectividad | Calidad de conexión del dispositivo |
| Eventos | Alarmas o cambios de estado |

---

# 1.2 Modelo de almacenamiento

Los datos recolectados por las estaciones se almacenan en una **base de datos central del SATC**.

Se recomienda un modelo híbrido que permita manejar diferentes tipos de información.

| Tipo de base de datos | Uso |
|---|---|
| Base de datos de series de tiempo | Almacenamiento de telemetría |
| Base de datos relacional | Usuarios, estaciones y eventos |
| Almacenamiento de logs | Auditoría y mantenimiento |

Este modelo permite analizar **tendencias históricas y facilitar la toma de decisiones**.

---

# 1.3 Flujo de datos

El flujo de información dentro del sistema es el siguiente:

<img width="681" height="281" alt="IoTDiagram drawio" src="https://github.com/user-attachments/assets/3ef22975-7094-4e08-86f9-0964e27da377" />


Este flujo permite integrar los **datos comunitarios con el sistema institucional de monitoreo**.

---

# 2. Capa de Aplicación (Lógica)

La capa de aplicación implementa la **lógica de negocio del sistema**, encargada de procesar los datos y generar alertas.

---

# 2.1 Procesamiento de eventos

El sistema ejecuta los siguientes procesos.

| Proceso | Descripción |
|---|---|
| Ingesta de datos | Recepción de telemetría desde estaciones |
| Validación | Verificación de integridad y formato |
| Evaluación de umbrales | Comparación con niveles críticos |
| Generación de alertas | Activación de alarmas locales y notificaciones |
| Registro histórico | Almacenamiento de eventos |

---

# 2.2 Evaluación de alertas

El sistema clasifica el riesgo en cuatro niveles.

| Nivel | Descripción | Acción |
|---|---|---|
| Normal | Condiciones seguras | Monitoreo continuo |
| Amarillo | Incremento del nivel del agua | Alerta preventiva |
| Rojo | Riesgo inminente | Evacuación inmediata |

Cuando se detecta un **nivel rojo**, el sistema envía **notificaciones a las autoridades y a la comunidad**.

---

# 2.3 Servicios de la aplicación

La plataforma ofrece los siguientes servicios.

- Visualización de datos
- Historial de niveles del agua vs tiempo
- Gestión de estaciones IoT  
- Gestión de usuarios comunitarios  
- Sistema de notificaciones  

---

# 3. Visualización

El tablero de control incluye ayudas visuales que permiten interpretar rápidamente el estado de la quebrada.

Estas visualizaciones permiten **identificar tendencias, detectar situaciones de riesgo y apoyar la toma de decisiones**.

---

# Visualización 1: Gráfica de nivel del agua vs tiempo

## Descripción

Esta visualización corresponde a una **gráfica temporal** que muestra la evolución del nivel del agua detectado por las estaciones IoT.

- **Eje X:** tiempo (horas)
- **Eje Y:** nivel del agua en metros
- **Curva:** evolución del nivel del agua
- **Líneas de referencia:** umbrales de alerta

Esta gráfica permite identificar **tendencias de crecimiento del nivel del agua en tiempo real**.

---

## Decisiones que soporta

Esta visualización permite tomar decisiones como:

- Detectar **tendencias de aumento del nivel del agua**
- Identificar **posibles crecientes repentinas**
- Activar **protocolos de alerta temprana**
- Priorizar zonas de monitoreo

---

## Datos que informan la decisión

La gráfica utiliza los siguientes datos:

- Nivel del agua medido por sensores ultrasónicos
- Historial de mediciones
- Umbrales de alerta definidos por el sistema

---

## Personas que toman decisiones

Las decisiones basadas en esta visualización pueden ser tomadas por:

- Autoridades de gestión del riesgo
- Operadores del sistema SATC
- Líderes comunitarios
- Equipos de respuesta a emergencias

---

# Visualización 2: Mapa de estaciones

## Descripción

La segunda visualización corresponde a un **mapa geográfico** que muestra la ubicación de las estaciones de monitoreo.

Cada estación se representa mediante un marcador de color que indica su estado.

| Color | Estado |
|---|---|
| Verde | Normal |
| Amarillo | Advertencia |
| Rojo | Emergencia |

---

## Decisiones que soporta

El mapa permite:

- Identificar **zonas críticas dentro de la cuenca**
- Priorizar **acciones de monitoreo**
- Coordinar **equipos de respuesta**
- Detectar **patrones geográficos de riesgo**

---

## Datos utilizados

Los datos utilizados incluyen:

- Ubicación geográfica de estaciones
- Nivel actual del agua
- Estado de alerta
- Última actualización

---

## Usuarios que toman decisiones

Esta visualización es utilizada por:

- Autoridades de gestión del riesgo
- Comunidad local
- Equipos de respuesta

---

# 4. Mockup del tablero de control

El siguiente mockup representa una **vista estática del tablero de control del sistema IoT**.

<img width="1161" height="761" alt="IoTMockUp drawio" src="https://github.com/user-attachments/assets/868cf78b-2995-4429-8013-f6486de9ab68" />


---

## Componentes del tablero

El tablero integra múltiples componentes que permiten comprender rápidamente el estado del sistema.

1. Indicadores generales del sistema  
2. Mapa de estaciones IoT  
3. Estado de estaciones  
4. Gráfica temporal de nivel del agua  
5. Panel de alertas activas  

Estos elementos permiten que los usuarios obtengan una **visión global del sistema en una sola pantalla**.

---

# 5. Explicación del diseño del tablero

El diseño del tablero se basa en **principios de buenas prácticas en visualización de datos y diseño de dashboards**.

---

## Principio de simplicidad

El tablero utiliza **elementos visuales simples** para facilitar la interpretación rápida del estado del sistema.

Se utilizan gráficos, colores contrastantes y agrupación lógica de información.

---

## Jerarquía visual

La interfaz prioriza la información más importante.

- Los **indicadores principales** se ubican en la parte superior.
- El **mapa de estaciones** y la **gráfica temporal** ocupan la mayor parte del espacio.
- Las **alertas activas** se muestran en un panel destacado.

---

## Codificación por color

El sistema utiliza colores para representar niveles de riesgo.

| Color | Significado |
|---|---|
| Verde | Condición normal |
| Amarillo | Advertencia |
| Rojo | Nivel crítico |

Este esquema coincide con los sistemas de alerta utilizados generalmente, que la sociedad suele entender.

---

## Interpretación rápida

El tablero permite identificar rápidamente:

- estaciones activas
- estaciones con riesgo
- nivel de agua
- estado de estaciones
- evolución del nivel del agua
- alertas activas

Esto permite reaccionar rápidamente ante **situaciones de emergencia**.

---

# 6. Uso de computación de borde / niebla

El sistema utiliza una arquitectura que combina **computación de borde (edge computing)** y **computación de niebla (fog computing)**.

---

# Computación de borde

Las estaciones IoT realizan procesamiento local para:

- lectura de sensores
- filtrado de datos
- evaluación de umbrales
- activación de alarmas locales

Esto permite generar alertas incluso si la conexión de red falla.

---

# Computación de niebla

El gateway comunitario actúa como nodo de niebla y realiza funciones adicionales.

- agregación de datos
- gestión de mensajes MQTT
- almacenamiento temporal
- envío de información al sistema central

---

# Justificación

El uso de edge/fog computing permite:

- reducir la latencia de las alertas
- mejorar resiliencia ante fallas de red
- disminuir tráfico hacia la nube
- garantizar operación en zonas rurales

---
# 7. Actualización del Canvas IoT

El Canvas IoT sintetiza las decisiones clave tomadas en el diseño del sistema, permitiendo visualizar de manera integrada los actores involucrados, los dispositivos utilizados, la infraestructura de comunicación y los servicios de la aplicación.

En cuanto a los **interesados**, el sistema está diseñado principalmente para apoyar a la comunidad de las zonas de Maltería, Juanchito y Verdum, quienes se ven directamente afectadas por posibles crecientes de la quebrada. Adicionalmente, participan como actores relevantes la Alcaldía de Manizales, los operadores del sistema SATC y los equipos de respuesta ante emergencias, quienes utilizan la información generada por el sistema para coordinar acciones de monitoreo, prevención y respuesta.

Respecto a los **dispositivos**, el sistema utiliza estaciones IoT equipadas con sensores que permiten medir variables relevantes para el monitoreo hidrológico. Entre estos dispositivos se incluyen sensores ultrasónicos para medir el nivel del agua, pluviómetros para registrar la precipitación y miras limnimétricas que permiten validar visualmente los niveles del cauce. Estas estaciones conforman la infraestructura de monitoreo distribuido en la cuenca.

En la **capa de red**, la comunicación entre los sensores y el gateway se realiza mediante tecnología LoRaWAN, la cual permite transmitir datos a larga distancia con bajo consumo energético, lo que resulta adecuado para entornos rurales o zonas con infraestructura limitada. Posteriormente, la información es transmitida hacia los servicios centrales del sistema mediante conectividad 4G/LTE.

En la **capa de sesión**, el sistema utiliza el protocolo MQTT para la transmisión de datos entre los dispositivos, el gateway y los servicios centrales. Este protocolo es ampliamente utilizado en sistemas IoT debido a su eficiencia, baja latencia y capacidad para manejar comunicaciones basadas en publicación y suscripción.

En relación con la **gestión de datos**, el sistema almacena la telemetría proveniente de los sensores, los registros de eventos generados por el sistema y los reportes o validaciones comunitarias. Esta información permite analizar tendencias históricas, identificar eventos críticos y apoyar los procesos de toma de decisiones.

Finalmente, en la **capa de aplicación**, el sistema ofrece servicios orientados a la visualización y gestión de la información. Entre estos servicios se encuentra el tablero de control, que permite visualizar el estado del sistema en tiempo real, la evolución del nivel del agua y las alertas activas, facilitando así la toma de decisiones por parte de las autoridades y la comunidad.

---

# 8. Video de presentación

El video de presentación explica las decisiones de diseño del sistema IoT utilizando el Canvas como estructura principal. En el video se describe el problema abordado por el sistema, los interesados involucrados, la arquitectura general de la solución y las decisiones tomadas en cada una de las capas del sistema IoT. Asimismo, se presenta el mockup del tablero de control y se argumenta cómo las visualizaciones propuestas apoyan la toma de decisiones frente a posibles eventos de creciente.
---

## Contenido del video

1. Introducción del problema  
2. Interesados y requisitos  
3. Arquitectura del sistema  
4. Diseño de las capas IoT  
5. Explicación del tablero de control  
6. Uso de edge y fog computing  

