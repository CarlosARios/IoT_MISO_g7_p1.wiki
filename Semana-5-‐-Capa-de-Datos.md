## 1. Recolección de datos
**Fuentes:** estaciones IoT comunitarias (sensores de nivel de agua y lluvia) y reportes ciudadanos validados con miras limnimétricas.

**Variables:** `waterLevelCm`, `rainMm`, `alertLevel (0–3)`, `batteryPct`, `healthFlags`, metadatos (`stationId`, `timestamp`, `geo`).

**Frecuencias (parámetros base):** nivel cada **10–30 s**; lluvia cada **1–5 min**; telemetría **cada 3–5 min**; eventos de alerta **inmediatos** al cambio de umbral.

**Transporte y sesión:** **MQTT sobre TLS** con **QoS 1** para telemetría y **QoS 2** (o QoS 1 + deduplicación) para eventos de alerta; uso de mensajes retenidos para último estado.

**Formato de payload:**
- **Binario compacto (30–60 bytes)** para telemetría frecuente.  
- **JSON compacto (120–300 bytes)** para depuración e integración.  
Campos obligatorios: `stationId`, `timestamp`, `geo`, `waterLevelCm`, `rainMm`, `alertLevel`, `batteryPct`, `healthFlags`, `integrity` (checksum/HMAC). ¡

**Tolerancia a fallas:** almacenamiento local ≥ **24 h** y reintentos automáticos con confirmación (conocido como ACK).

## 2. Limpieza de datos
**Necesidad:** sí, por riesgo de lecturas anómalas, duplicados (reintentos), timestamps desordenados o campos incompletos. 

**Criterios y responsabilidades por capa:**

- **Dispositivo:** validación de rango físico (ej. nivel ≥ 0 y ≤ altura), descarte de lecturas corruptas y smoothing. **Motivo:** minimizar ruido con bajo costo energético.
- **Gateway/SATC:** validación de esquema, verificación de integridad (checksum/HMAC), deduplicación por `messageId/seqNo`, ordenación por `timestamp`, marcar como "dato sospechoso" si |sensor − mira| > ±10 cm. **Motivo:** más cómputo y control de colas.
- **Adaptador SATC a SATI:** normalización final, auditoría y trazabilidad de ACK. **Motivo:** cumplir RC07/HA03 y reducir rechazos del API.

**Reglas ejemplo:**
- Marcar como sospechoso si `batteryPct < 15%` y hay variaciones abruptas consecutivas.
- Descarta lecturas con `timestamp` futuro > 2 min o atraso > 24 h (salvo modo offline).

## 3. Almacenamiento (con TimescaleDB)

El sistema utiliza **PostgreSQL + TimescaleDB** como estrategia híbrida: datos **maestros** en modelo relacional y **series temporales** (telemetría, eventos y reportes ciudadanos) en **hypertables** de TimescaleDB. Beneficios: inserción rápida, consultas por ventanas, compresión, retención y agregados continuos, manteniendo SQL estándar y una sola pila tecnológica. \uE200cite\uE202turn1search1\uE201

### 3.1. Hypertables de series temporales

**TelemetryRecord** (mediciones periódicas):
```sql
CREATE TABLE telemetry_record (
  station_id      TEXT        NOT NULL,
  ts              TIMESTAMPTZ NOT NULL,
  lat             DOUBLE PRECISION,
  lon             DOUBLE PRECISION,
  water_level_cm  INTEGER,
  rain_mm         DOUBLE PRECISION,
  alert_level     SMALLINT,
  battery_pct     SMALLINT,
  health_flags    TEXT[],
  rssi            SMALLINT,
  PRIMARY KEY (station_id, ts)
);
SELECT create_hypertable('telemetry_record', 'ts');
```

**AlertEvent** (cruces de umbral):
```sql
CREATE TABLE alert_event (
  station_id     TEXT        NOT NULL,
  ts             TIMESTAMPTZ NOT NULL,
  alert_level    SMALLINT    NOT NULL,
  reason         TEXT,
  data_snapshot  JSONB,
  PRIMARY KEY (station_id, ts, alert_level)
);
SELECT create_hypertable('alert_event', 'ts');
```

**CitizenReport** (observaciones comunitarias):
```sql
CREATE TABLE citizen_report (
  station_id        TEXT        NOT NULL,
  ts                TIMESTAMPTZ NOT NULL,
  observed_level_cm INTEGER,
  comment           TEXT,
  evidence_url      TEXT,
  PRIMARY KEY (station_id, ts)
);
SELECT create_hypertable('citizen_report', 'ts');
```

**Políticas recomendadas:**
- Compresión automática a los **7 días** y **retención** (ej. **180 días**) en `telemetry_record`, `alert_event` y `citizen_report`.  
- **Continuous Aggregates** cada **5 min**/**1 h** para promedios/percentiles que alimentan el API SATI y tableros. \uE200cite\uE202turn1search1\uE201

### 3.2. Relacional (PostgreSQL estándar)

Entidades con integridad referencial y trazabilidad:
- **Station(stationId PK, name, lat, lon, installDate, status, deviceType)**  
- **ThresholdConfig(id PK, stationId FK, yellow, orange, red, validFrom, validTo, author)**  
- **User(userId PK, name, role, contact, org)**  
- **MaintenanceLog(id PK, stationId FK, date, action, responsible, notes)**  
- **SatiDelivery(id PK, payloadHash, createdAt, sentAt, ackAt, status, retries)**  

**Distribución:**
- **TimescaleDB (hypertables):** `telemetry_record`, `alert_event`, `citizen_report`.  
- **Relacional:** maestros, configuración, bitácoras y auditoría. \uE200cite\uE202turn1search1\uE201

**Justificación:**
- Cumple **HA02** (0% pérdida) al evitar cuellos de botella de ingestión y soportar colas/ACK.  
- Soporta **HA07** (alerta ≤30 s) con consultas eficientes por tiempo.  
- Mantiene **RC07** (interoperabilidad) y **RC10** (escalabilidad) usando una sola base y particionamiento temporal. \uE200cite\uE202turn1search1\uE201

## 4. Procesamiento de datos

**Modos complementarios:**
- **Streaming** (tiempo casi real): evaluación de umbrales, generación de notificaciones comunitarias, actualización de estado retenido por estación. **Justificación:** HA01/HA07 exigen reacción ≤ 5–30 s.
- **Transaccional:** gestión de estaciones, usuarios, bitácoras y cambios de configuración.
- **Batch** (horario/diario): estadísticas descriptivas, control de calidad (tendencias, *outliers*), consolidación para SATI y respaldos.

**Métricas clave:**
- Disponibilidad de estaciones, % de pérdida (esperada 0% por ACK/colas), latencia de ingesta, sin sentidos de sensor–mira, estado de batería y RSSI. 

## 5. Visualización/Organización de los datos

### 5.1 Tipos de datos recolectados

El sistema recolecta tres tipos principales de datos:
#### Datos de sensores

| Variable | Descripción |
|---|---|
| Nivel de agua | Altura del nivel del cauce detectado por sensor ultrasónico |
| Precipitación | Cantidad de lluvia registrada por el pluviómetro |
| Nivel de alerta | Estado del sistema (Normal, Amarillo, Rojo) |
| Batería | Porcentaje de carga del dispositivo |
| Estado del sensor | Indicadores de salud del sistema |

#### Datos comunitarios

| Variable | Descripción |
|---|---|
| Observación visual | Validación manual del nivel de agua |
| Usuario | Identificación del observador |
| Fecha y hora | Momento del registro |

#### Datos del sistema

| Variable | Descripción |
|---|---|
| ID estación | Identificador único del nodo |
| Ubicación | Coordenadas geográficas |
| Estado de conectividad | Calidad de conexión del dispositivo |
| Eventos | Alarmas o cambios de estado |

---

### 5.2 Modelo de almacenamiento

Los datos recolectados por las estaciones se almacenan en una **base de datos central del SATC**.

Se recomienda un modelo híbrido que permita manejar diferentes tipos de información.

| Tipo de base de datos | Uso |
|---|---|
| Base de datos de series de tiempo | Almacenamiento de telemetría |
| Base de datos relacional | Usuarios, estaciones y eventos |
| Almacenamiento de logs | Auditoría y mantenimiento |

Este modelo permite analizar **tendencias históricas y facilitar la toma de decisiones**.

---

### 5.3 Flujo de datos

El flujo de información dentro del sistema es el siguiente:

<img width="681" height="281" alt="IoTDiagram drawio" src="https://github.com/user-attachments/assets/3ef22975-7094-4e08-86f9-0964e27da377" />


Este flujo permite integrar los **datos comunitarios con el sistema institucional de monitoreo**.
