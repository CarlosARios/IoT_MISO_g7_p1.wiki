## **Repositorio Del Código:** [Edited Realtime-Monitoring-webApp](https://github.com/MichaelDylanBlanquicettCarvajal/Realtime-Monitoring-webApp)

# Inserción y Consulta en PostgreSQL vs TimescaleDB

## Inserción de datos (generate_data)

Durante la ejecución del comando:

```
python manage.py generate_data
```

en ambas máquinas, se observó:

- **PostgreSQL:** insertó 500.000 registros en ~30 minutos.  
- **TimescaleDB:** insertó los mismos datos en ~1 hora y 40 minutos.  
  - Los primeros 100k fueron rápidos.  
  - A partir de ahí, la velocidad disminuyó progresivamente.  
  - Los últimos 100k fueron los más lentos.

### ¿Por qué PostgreSQL fue más rápido?

La razón está en el **tipo de carga** y los conceptos de **batch vs stream** explicados en la clase:

| Concepto | Batch | Stream |
|---------|-------|--------|
| Propósito | Procesar grandes volúmenes en un solo bloque | Procesar datos poco después de generarse |
| Patrones de escritura | Escritura masiva | Escrituras pequeñas y continuas |
| Optimización | Rendimiento en lotes | Baja latencia en ingestión continua |

El comando `generate_data` **no simula un flujo continuo de IoT**, sino una carga **batch grande y concentrada**.  

- PostgreSQL está diseñado para manejar inserciones masivas **sin sobrecarga adicional**.  
- TimescaleDB, aunque basado en PostgreSQL, añade mecanismos especiales:
  - creación y administración de **chunks**,  
  - mantenimiento de metadatos de series de tiempo,  
  - planificación interna optimizada para **eventos continuos**, no para lotes enormes.

 **Resultado:**  
TimescaleDB recibe más “trabajo extra” durante un batch grande, por eso se vuelve progresivamente más lenta. PostgreSQL, al no tener esa sobrecarga, mantiene un rendimiento más estable.

## Consulta de datos (JMeter)

Imagenes de los resultados:

#### TimescaleDB
<img width="1431" height="165" alt="Captura de pantalla 2026-02-23 162228" src="https://github.com/user-attachments/assets/70bb761a-1b6d-4997-b27a-3c8fb5338e77" />
<img width="619" height="415" alt="Captura de pantalla 2026-02-23 162250" src="https://github.com/user-attachments/assets/3017aa9f-ae63-4e9f-92e1-60619ca50ef5" />


#### PostgreSQL
<img width="1423" height="162" alt="Captura de pantalla 2026-02-23 162222" src="https://github.com/user-attachments/assets/f0978a7d-946b-418e-832d-a8b7d4cfe500" />
<img width="654" height="382" alt="Captura de pantalla 2026-02-23 162502" src="https://github.com/user-attachments/assets/1b84ed75-f027-4e27-97ec-2a326d7fb370" />


En las pruebas de consulta con JMeter:

- **TimescaleDB:** latencias promedio ~3.1 segundos  
- **PostgreSQL:** latencias promedio ~54–58 segundos

Una diferencia muy amplia.

### ¿Por qué TimescaleDB consulta más rápido?

Aquí sí se ve la optimización natural de TimescaleDB para **series de tiempo**:

- Usa **hypertables**, que dividen los datos en particiones temporales (chunks).
- Cuando consultas por rangos de tiempo, TimescaleDB:
  - solo lee los chunks relevantes,  
  - evita recorrer toda la tabla,  
  - aplica índices temporales optimizados.

En cambio, PostgreSQL:

- Consulta la tabla completa o grandes partes de ella,  
- No tiene el particionamiento temporal transparente que ofrece TimescaleDB.

**Resultado:**  
TimescaleDB entrega respuestas más rápidas en queries típicas de IoT, donde se consulta por tiempo.

## Conclusión General

### Inserción de datos — **PostgreSQL es mejor**
Porque el escenario es un **batch masivo**, y PostgreSQL maneja mejor este patrón.  
TimescaleDB, diseñado para **streaming** y datos continuos, incurre en sobrecostos administrativos que afectan su rendimiento en lotes grandes.

### Consulta de datos — **TimescaleDB es mejor**
Porque sus estructuras internas (hypertables + particiones temporales) optimizan fuertemente las **consultas basadas en tiempo**, típicas en sistemas IoT.

# Funciones nuevas añadidas

Se implementaron los siguientes endpoints en ambas aplicaciones (PostgreSQL y TimescaleDB):

- **/data/stream/**: Devuelve el dato más reciente registrado (consulta tipo stream).
- **/data/batch/?start=...&end=...&limit=...**: Devuelve un lote de datos en un rango de tiempo, con límite configurable (consulta tipo batch).

Estas funciones permiten medir el rendimiento en escenarios de consulta masiva y consulta en tiempo real, facilitando la comparación entre ambos motores.

## Fragmentos de código de las nuevas funciones

### PostgreSQL
- **Stream:** Obtiene el dato más reciente.
```python
last_data = Data.objects.latest('time')
```
- **Batch:** Obtiene un lote de datos en un rango de tiempo, limitado.
```python
batch = Data.objects.filter(time__gte=start, time__lte=end)[:limit]
```

### TimescaleDB
- **Stream:** Obtiene el dato más reciente.
```python
last_data = Data.objects.order_by('-time').first()
```
- **Batch:** Obtiene un lote de datos en un rango de tiempo, limitado.
```python
batch = Data.objects.filter(time__gte=int(start), time__lte=int(end))[:limit]
```

Estos fragmentos muestran la lógica principal de los endpoints para consulta stream y batch, diferenciando entre PostgreSQL y TimescaleDB. El endpoint stream busca el dato más reciente, mientras que el batch filtra por rango de tiempo y aplica un límite.

## Funciones Añadidas y Resultados por Ver

### Endpoints implementados

Se añadieron dos endpoints en ambas aplicaciones (PostgreSQL y TimescaleDB):

- **Stream:**  
  - `/data/stream/`  
  - Devuelve el dato más reciente registrado (simula consulta en tiempo real).
- **Batch:**  
  - `/data/batch/?start=...&end=...&limit=...`  
  - Devuelve un lote de datos en un rango de tiempo, con límite configurable (simula consulta masiva).

### Resultados por ver

#### Hipótesis sobre el rendimiento:

- **Batch (consulta masiva):**
  - **PostgreSQL:**  
    - Puede mostrar latencias más altas, especialmente si la tabla es grande y no está particionada.
    - El acceso a grandes volúmenes de datos puede ser menos eficiente.
  - **TimescaleDB:**  
    - Esperamos latencias menores, gracias a la optimización por chunks y particiones temporales.
    - La consulta por rango de tiempo debería ser mucho más rápida.

- **Stream (último dato):**
  - **PostgreSQL:**  
    - Latencia baja, ya que solo busca el registro más reciente.
    - No debería haber diferencia significativa con TimescaleDB en este caso.
  - **TimescaleDB:**  
    - También latencia baja, pero podría ser aún más eficiente si el chunk más reciente está en memoria.

#### Hipótesis generales:

- **TimescaleDB** debería sobresalir en consultas por tiempo (batch), mostrando latencias mucho menores.
- **PostgreSQL** podría ser más rápido en inserciones masivas, pero menos eficiente en consultas de series de tiempo.
- En consultas tipo stream (último dato), ambos motores deberían comportarse de manera similar, salvo que la tabla sea extremadamente grande.

## Conclusión General

### Inserción de datos — **PostgreSQL es mejor**
Porque el escenario es un **batch masivo**, y PostgreSQL maneja mejor este patrón.  
TimescaleDB, diseñado para **streaming** y datos continuos, incurre en sobrecostos administrativos que afectan su rendimiento en lotes grandes.

### Consulta de datos — **TimescaleDB es mejor**
Porque sus estructuras internas (hypertables + particiones temporales) optimizan fuertemente las **consultas basadas en tiempo**, típicas en sistemas IoT.

# Funciones nuevas añadidas

Se implementaron los siguientes endpoints en ambas aplicaciones (PostgreSQL y TimescaleDB):

- **/data/stream/**: Devuelve el dato más reciente registrado (consulta tipo stream).
- **/data/batch/?start=...&end=...&limit=...**: Devuelve un lote de datos en un rango de tiempo, con límite configurable (consulta tipo batch).

Estas funciones permiten medir el rendimiento en escenarios de consulta masiva y consulta en tiempo real, facilitando la comparación entre ambos motores.

## Fragmentos de código de las nuevas funciones

### PostgreSQL
- **Stream:** Obtiene el dato más reciente.
```python
last_data = Data.objects.latest('time')
```
- **Batch:** Obtiene un lote de datos en un rango de tiempo, limitado.
```python
batch = Data.objects.filter(time__gte=start, time__lte=end)[:limit]
```

### TimescaleDB
- **Stream:** Obtiene el dato más reciente.
```python
last_data = Data.objects.order_by('-time').first()
```
- **Batch:** Obtiene un lote de datos en un rango de tiempo, limitado.
```python
batch = Data.objects.filter(time__gte=int(start), time__lte=int(end))[:limit]
```

Estos fragmentos muestran la lógica principal de los endpoints para consulta stream y batch, diferenciando entre PostgreSQL y TimescaleDB. El endpoint stream busca el dato más reciente, mientras que el batch filtra por rango de tiempo y aplica un límite.

## Funciones Añadidas y Resultados por Ver

### Endpoints implementados

Se añadieron dos endpoints en ambas aplicaciones (PostgreSQL y TimescaleDB):

- **Stream:**  
  - `/data/stream/`  
  - Devuelve el dato más reciente registrado (simula consulta en tiempo real).
- **Batch:**  
  - `/data/batch/?start=...&end=...&limit=...`  
  - Devuelve un lote de datos en un rango de tiempo, con límite configurable (simula consulta masiva).

### Resultados por ver

#### Hipótesis sobre el rendimiento:

- **Batch (consulta masiva):**
  - **PostgreSQL:**  
    - Puede mostrar latencias más altas, especialmente si la tabla es grande y no está particionada.
    - El acceso a grandes volúmenes de datos puede ser menos eficiente.
  - **TimescaleDB:**  
    - Esperamos latencias menores, gracias a la optimización por chunks y particiones temporales.
    - La consulta por rango de tiempo debería ser mucho más rápida.

- **Stream (último dato):**
  - **PostgreSQL:**  
    - Latencia baja, ya que solo busca el registro más reciente.
    - No debería haber diferencia significativa con TimescaleDB en este caso.
  - **TimescaleDB:**  
    - También latencia baja, pero podría ser aún más eficiente si el chunk más reciente está en memoria.

#### Hipótesis generales:

- **TimescaleDB** debería sobresalir en consultas por tiempo (batch), mostrando latencias mucho menores.
- **PostgreSQL** podría ser más rápido en inserciones masivas, pero menos eficiente en consultas de series de tiempo.
- En consultas tipo stream (último dato), ambos motores deberían comportarse de manera similar, salvo que la tabla sea extremadamente grande.

## Conclusión General

### Inserción de datos — **PostgreSQL es mejor**
Porque el escenario es un **batch masivo**, y PostgreSQL maneja mejor este patrón.  
TimescaleDB, diseñado para **streaming** y datos continuos, incurre en sobrecostos administrativos que afectan su rendimiento en lotes grandes.

### Consulta de datos — **TimescaleDB es mejor**
Porque sus estructuras internas (hypertables + particiones temporales) optimizan fuertemente las **consultas basadas en tiempo**, típicas en sistemas IoT.