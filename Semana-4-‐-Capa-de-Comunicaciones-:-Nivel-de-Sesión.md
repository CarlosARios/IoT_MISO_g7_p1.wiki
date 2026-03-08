

## 1. Especificación de las capacidades de comunicación requeridas

La capa de sesión define cómo los dispositivos IoT intercambian información con el gateway y con los servicios centrales del sistema SATC.

### Tamaño mínimo de datos por mensaje

Cada estación transmite telemetría que incluye:

| Campo | Descripción |
|---|---|
stationId | Identificador de la estación |
timestamp | fecha y hora de la medición |
geo | ubicación geográfica |
waterLevelCm | nivel del agua |
rainMm | precipitación |
alertLevel | nivel de alerta |
batteryPct | porcentaje de batería |
health | estado del dispositivo |

El tamaño estimado del mensaje es:

| Formato | Tamaño |
|---|---|
Payload binario | 30–60 bytes |
JSON | 120–300 bytes |

---

### Requerimientos de calidad de servicio (QoS)

| Requisito | Descripción |
|---|---|
Fiabilidad | confirmación de entrega de mensajes |
Latencia | alertas propagadas en menos de 30 segundos |
Entrega eventual | telemetría normal tolera latencias de segundos |
Orden de mensajes | control mediante identificador de secuencia |

---

### Requerimientos de seguridad

Para proteger el sistema se consideran los siguientes mecanismos:

| Requisito | Implementación |
|---|---|
Autenticación | credenciales únicas por dispositivo |
Confidencialidad | cifrado TLS o DTLS |
Integridad | firmas digitales o HMAC |
Control de acceso | roles para configuración y monitoreo |

---

### Descubrimiento y registro de dispositivos

Se implementa un esquema de registro controlado:

1. Configuración inicial manual del `stationId` y credenciales.
2. La estación envía un mensaje **HELLO / REGISTER** al gateway.
3. El gateway valida la identidad del dispositivo.
4. Se habilita el envío de telemetría.

Este proceso evita la conexión de dispositivos no autorizados.

---

# 2. Protocolos IoT candidatos (capa de sesión)

Se consideran tres protocolos ampliamente utilizados en sistemas IoT.

| Protocolo | Descripción |
|---|---|
MQTT | protocolo publish/subscribe sobre TCP |
CoAP | protocolo ligero sobre UDP |
HTTP/REST | protocolo web tradicional |

---

# 3. Comparación de protocolos de sesión

| Criterio | MQTT | CoAP | HTTP |
|---|---|---|---|
Modelo | Publish / Subscribe | Request / Response | Request / Response |
Overhead | Bajo | Muy bajo | Alto |
QoS | QoS 0/1/2 | Confirmable | No nativo |
Consumo energético | Bajo | Muy bajo | Alto |
Escalabilidad | Alta | Media | Media |
Seguridad | TLS | DTLS | TLS |

---

# 4. Justificación del protocolo seleccionado

El protocolo seleccionado para la capa de sesión es **MQTT**.

Las razones principales son:

- **Alta fiabilidad:** MQTT soporta niveles de QoS que permiten garantizar la entrega de mensajes.
- **Bajo consumo energético:** adecuado para dispositivos IoT alimentados por baterías.
- **Arquitectura publish/subscribe:** facilita la distribución de eventos de alerta a múltiples consumidores.
- **Escalabilidad:** permite agregar nuevas estaciones sin modificar el sistema existente.
- **Integración con sistemas backend:** los brokers MQTT pueden integrarse fácilmente con colas de mensajes y servicios en la nube.

---

# 5. Parámetros recomendados para MQTT

| Parámetro | Configuración |
|---|---|
QoS telemetría | QoS 1 |
QoS alertas críticas | QoS 2 |
Retained messages | último estado de alerta |
Keep-alive | 60–120 segundos |

Ejemplo de tópicos utilizados:

´satc/station/{id}/telemetry´
´satc/station/{id}/alert´
´satc/station/{id}/health´

---

# 6. Integración con SATI

El gateway del sistema SATC funciona como intermediario entre la red IoT y la plataforma institucional SATI.

El adaptador implementa:

- cola de mensajes persistente
- validación de esquema
- reintentos con backoff exponencial
- registro de confirmaciones (ACK)

Esto garantiza que los datos generados por las estaciones sean transmitidos de forma confiable hacia los sistemas institucionales.
