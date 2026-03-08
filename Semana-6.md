
# Semana 6 — Capa de Aplicación (Lógica) · SATC Manizales

## 1. Procesamiento de eventos
Los eventos definen **condiciones** (si/entonces) que generan **acciones** sobre el mundo físico/virtual. Se ejecutan en un *Event Engine* en modo **streaming** consumiendo telemetría y señales del gateway.

### 1.1 Cruce de umbral (nivel de agua)
- **Condición:** `waterLevelCm` cruza umbral **Amarillo**, **Naranja** o **Rojo** (↑ o ↓).  
- **Fuente:** mensaje MQTT `satc/station/{id}/alert` / telemetría.  
- **Acciones:**
  * Registrar `AlertEvent` (TimescaleDB).  
  * Actualizar estado retenido por estación.  
  * Notificación comunitaria (WhatsApp/SMS/app).  
  * Encolar y enviar al **API SATI** mediante adaptador con validación/ACK.  
- **Requisitos:** RF04, RF06, RF07, RF08, RF09; HA01, HA07. 

### 1.2 Dato sospechoso (sensor vs mira limnimétrica)
- **Condición:** |sensor − mira| > **±10 cm** o lectura fuera de rango físico.  
- **Acciones:** marcar registro, crear auditoría en `MaintenanceLog`, notificar a operador.  
- **Requisitos:** RF05, RF12; HA06; RC08.

### 1.3 Batería baja / salud del dispositivo
- **Condición:** `batteryPct < 15%` o `healthFlags` críticos.  
- **Acciones:** modo degradado (reducir frecuencia de transmisión), crear `AlertEvent`, alertar a vigilante.  
- **Requisitos:** RF12; HA05; RC02–RC04.

### 1.4 Pérdida / recuperación de conectividad
- **Condición:** estación sin ACK > X min o reconexión.  
- **Acciones:** actualizar estado online/offline, reintentos y reenvío desde buffer (≥24 h) con deduplicación.  
- **Requisitos:** RF10, RF13; HA02; RC02; RC10.

### 1.5 Error/timeout del API SATI
- **Condición:** respuesta de error o timeout al enviar.  
- **Acciones:** aplicar *backoff* exponencial, mantener en cola persistente, reintentar hasta ACK; trazar en `SatiDelivery`.  
- **Requisitos:** RF14; HA04; HA03.

> **Nota:** Las reglas de correlación (por estación/ventana) y la idempotencia de mensajes se soportan con `messageId/seqNo` y *hash* del payload. 

## 2. Servicios
### 2.1 Panel de estado por estación (Web/Móvil)
- **Descripción:** visualiza nivel, lluvia, umbral, batería, conectividad y último evento.  
- **Datos:** retained MQTT + consultas a TimescaleDB (últimos N min).  
- **Usuarios:** comunidad, escuelas, operadores.  
- **RF/RC:** RF01–RF04, RF06–RF08; RC01, RC06.

### 2.2 Notificaciones comunitarias inteligentes
- **Descripción:** distribución automática de alertas por WhatsApp/SMS/app según umbral y protocolo local.  
- **Datos:** `AlertEvent`, `ThresholdConfig`, ubicación.  
- **RF/RC:** RF04, RF07, RF08; HA01, HA07.

### 2.3 Consola de operador SATC
- **Descripción:** gestión y auditoría: discrepancias sensor–mira, salud, mantenimiento, trazabilidad a SATI.  
- **Datos:** `TelemetryRecord`, `CitizenReport`, `MaintenanceLog`, `SatiDelivery`.  
- **RF/RC:** RF05, RF12, RF09; RC07, RC09.

### 2.4 Adaptador SATC → SATI (Integración)
- **Descripción:** transforma/valida esquema, cola persistente, reintentos, firma/HMAC, trazabilidad de ACK.  
- **Datos:** *events/telemetry* normalizados.  
- **RF/RC:** RF09, RF14; HA03, HA04; RC07, RC09.

## 3. Seguridad
### 3.1 Alternativas evaluadas
- **OAuth2/OIDC + JWT** (Auth0/Azure AD/B2C): estándar, roles granulares, sesiones cortas.  
- **Sesiones locales** (tokens de servidor): simple pero menos robusto.  
- **API Keys rotables** (para microservicios): adecuadas entre servicios, no para usuarios finales.

### 3.2 Decisiones
- **Usuarios humanos (UIs):** OAuth2/OIDC + JWT; roles: *Comunidad*, *Vigilante*, *Operador SATC*, *Admin*.  
- **Servicios internos:** API Keys rotables + TLS mutuo si aplica.  
- **Dispositivos:** credenciales únicas + MQTT sobre **TLS**.

### 3.3 Controles complementarios
- Autorización por rol/recurso (RBAC) en API.  
- Cifrado en tránsito (TLS) y en reposo (cifrado de disco/columnas sensibles).  
- Auditoría: `SatiDelivery`, `MaintenanceLog`, *access logs*.  
- Limitación de tasa, *throttling* y protección CSRF/CORS en UIs.  
- Validación estricta de *payloads* y sanitización contra inyección.

## 4. Diagrama de Componentes (UML)
componentes de UI, API SATC, Event Engine, Notificaciones, Ingesta MQTT, Adaptador SATC→SATI y Bases de Datos. Relaciones: UIs→API; Event Engine↔Notificaciones/Adaptador; todos→DB; Estaciones→Gateway→Ingesta.

<img width="1392" height="412" alt="SATC_Component_Diagram" src="https://github.com/user-attachments/assets/ed5a23e5-0320-4cfc-85e8-2a42f053028c" />

## 5. Diagrama de Despliegue (UML)
nodos físicos/lógicos y dónde corre cada componente: Estación IoT, Gateway (Raspberry Pi/MiniPC), Servidor SATC (nube/on‑prem) y SATI (externo).

<img width="1643" height="201" alt="SATC_Deployment_Diagram" src="https://github.com/user-attachments/assets/eb4af406-29cd-498c-b0c4-a625d1368c00" />

## 6. Anexos
- **Tópicos MQTT sugeridos:** `satc/station/{id}/telemetry`, `satc/station/{id}/alert`, `satc/station/{id}/health`. 
- **Convenciones de estado:** *Normal (0)*, *Amarillo (1)*, *Naranja (2)*, *Rojo (3)*. 
- **Buenas prácticas:** idempotencia por `messageId/seqNo` y *hash* de payload; *backoff* exponencial para SATI.

