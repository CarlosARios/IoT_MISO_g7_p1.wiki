# Capa de Comunicaciones – Nivel de Red

## 1. Especificación de las capacidades de red requeridas

El sistema IoT propuesto consiste en estaciones de monitoreo ubicadas en puntos críticos de la cuenca de la quebrada Manizales, cuyo objetivo es detectar condiciones de riesgo de crecientes súbitas y emitir alertas tempranas a la comunidad y a las autoridades.

Para dimensionar la capa de red se consideran las variables medidas por cada estación:

- Nivel del agua
- Precipitación
- Nivel de alerta
- Estado de batería
- Estado de salud del dispositivo

Cada estación transmite telemetría periódicamente hacia un gateway comunitario (SATC).

### Tamaño estimado de mensajes

Cada mensaje incluye:

| Campo | Tamaño estimado |
|---|---|
stationId | 8–16 bytes |
timestamp | 8–24 bytes |
ubicación | 8–24 bytes |
nivel de agua | 4 bytes |
precipitación | 4 bytes |
nivel de alerta | 1 byte |
estado batería | 1 byte |
estado dispositivo | 1–2 bytes |
checksum / integridad | 2–32 bytes |

**Estimación total**

| Formato | Tamaño aproximado |
|---|---|
Payload binario | 30 – 60 bytes |
JSON | 120 – 300 bytes |

### Frecuencia de transmisión

| Tipo de medición | Frecuencia |
|---|---|
Nivel de agua | cada 1–5 minutos |
Precipitación | basado en eventos |
Estado de batería | cada 60 minutos |
Alertas | inmediato por evento |

### Volumen aproximado de datos

Asumiendo 10 estaciones, 60 bytes por mensaje y 12 mensajes por hora. El tráfico aproximado es:

10 estaciones × 60 bytes × 12 mensajes/hora ≈ 7.2 KB/h


Este volumen de datos es bajo, lo que permite utilizar tecnologías de bajo consumo energético.

### Área de cobertura requerida

La red debe cubrir zonas rurales y montañosas con conectividad limitada.

| Parámetro | Requerimiento |
|---|---|
Alcance mínimo | 2 – 10 km |
Consumo energético | bajo |
Número de dispositivos | escalable |
Cobertura | zonas rurales |

---

# 2. Tecnologías de comunicación susceptibles de ser usadas

Para la arquitectura propuesta se consideran dos enlaces de comunicación: El primero del nodo IoT al Gateway, y el segundo del Gateway a la plataforma ATC / SATI.

Las tecnologías consideradas incluyen:

| Tecnología | Tipo | Alcance | Consumo | Uso típico |
|---|---|---|---|---|
WiFi | LAN | 50–100 m | Alto | redes domésticas |
Zigbee | PAN | 10–100 m | Bajo | redes de sensores |
LoRaWAN | LPWAN | 2–15 km | Muy bajo | monitoreo ambiental |
NB-IoT | LPWAN celular | varios km | Bajo | redes celulares IoT |
4G/LTE | celular | nacional | Alto | conexión a internet |

---

# 3. Análisis comparativo de tecnologías

| Criterio | WiFi | Zigbee | LoRaWAN | NB-IoT |
|---|---|---|---|---|
Alcance | Bajo | Bajo | Alto | Alto |
Consumo energético | Alto | Bajo | Muy bajo | Bajo |
Cobertura rural | Baja | Baja | Alta | Media |
Infraestructura | Router | Coordinador | Gateway | Red celular |
Escalabilidad | Media | Media | Alta | Alta |
Adecuación al caso | Baja | Media | **Alta** | Media |

---

# 4. Justificación de la tecnología seleccionada

La arquitectura seleccionada utiliza:

**LoRaWAN para comunicación entre estaciones IoT y el gateway**, y  
**4G/LTE para comunicación entre el gateway y los servicios centrales SATC**.

Esta decisión se justifica por:

- **Cobertura:** LoRaWAN permite cubrir varios kilómetros en zonas rurales o montañosas.
- **Consumo energético:** los nodos pueden operar con baterías y paneles solares.
- **Escalabilidad:** es posible agregar nuevas estaciones sin modificar la red existente.
- **Costos:** requiere pocos gateways para cubrir grandes áreas.
- **Integración:** el gateway puede utilizar conectividad celular para enviar los datos a la plataforma SATC y posteriormente al SATI.

La topología resultante corresponde a una arquitectura **estrella jerárquica**:
Estaciones IoT → Gateway LoRaWAN → SATC → API SATI


---

# 5. Riesgos de seguridad en la capa de red

El sistema IoT puede enfrentar diversos riesgos de seguridad en el nivel de red.

| Riesgo | Descripción | Mitigación |
|---|---|---|
Intercepción de datos | Captura de mensajes inalámbricos | cifrado LoRaWAN |
Suplantación de dispositivos | Nodo falso envía datos | autenticación por credenciales |
Ataques de denegación de servicio | Saturación del gateway | limitación de tráfico |
Manipulación de datos | Alteración de mensajes | firmas / HMAC |
Acceso no autorizado | Modificación de configuración | control de roles |

Estas medidas permiten proteger la integridad, confidencialidad y disponibilidad de la información transmitida por el sistema.