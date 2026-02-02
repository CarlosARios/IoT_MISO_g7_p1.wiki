# Funciones principales de la capa de dispositivos

## Variables de monitoreo

### Hídricas
* **Nivel del Agua:** Es importante mantener el control del caudal de la quebrada Manizales.
* **Nivel de precipitación:** Indicar que nos brindará una alerta temprana, previo a una creciente súbita.

### Humanas
* **Control visual del cauce:** Mediante miras limnimétricas (reglas físicas en sitio), se podrá validar el crecimiento que va teniendo la quebrada.

### Control
* **Disponibilidad de los dispositivos:** Permite validar el estado de disponibilidad que tiene los sensores IoT, pueden indicarnos problemas de mantenimiento preventivo o correctivo, para evitar estados de inoperatividad.


## Definición de sensores

* Sensores de Ultrasonido
> Sensor Ultrasónico **JSN-SR04T**, es un dispositivo de bajo costo, industrial, resistente a la humedad y lluvia, con un rango de lectura de 20 cm a 6 metros, con un voltaje de funcionamiento de 3.0 - 5.5 v

* Pluviómetros
> Pluviometro MISOL de balancín, recolecta información de volumen de las precipitaciones, modelo "wh05312".

* Miras Limnimétricas
> Mira Limnimétrica de 2m - fnh-mlm2, metálica con materiales resistentes a la intemperie, numerada al decímetro y divisiones cada cm, con numeración amplia y en contraste, para una fácil lectura del nivel del caudal.

* Sensores de voltaje y corriente para la batería
> Placa Arduino o ESP32, permite una conexiones inalámbricas como wifi y bluetooth para una fácil comunicación de los dispositivos y entrega periódica de los datos para su análisis, cuenta con un modo de bajo consumo "Deep Sleep" permitiendo un manejo eficiente de la energía.

> Alarma Sonora como Buzzer de 5v de alto decibelio para brindar alertas inmediatas a las personas encargadas del monitoreo.

## Definición de frecuencia de muestreo

Contar con un información periódica y precisa nos permite tomar decisiones acertadas en su justo momento.

Sensor | Necesidad de lectura | Frecuencia de Muestreo | Justificación
-- | -- | -- | --
Nivel de Agua (Ultrasonido) | Detectar cambios rápidos en el cauce así desencadenar alertas visuales (Amarillo, Naranja, Rojo). | Cada 1 a 5 minutos | Las crecientes súbitas ocurren en tiempos muy cortos por lo tanto es necesario un monitoreo continuo.
Lluvia (Pluviómetro) | Predecir crecientes súbitas mediante el monitoreo de la precipitación acumulada. | Basado en eventos (Tiempo de lluvia) | El sensor debe activarse cada vez que detecte lluvia para medir intensidad de la precipitación, el consumo de energía solo ocurre en momentos de precipitación.
Miras Limnimétricas | Validación manual y visual del nivel del agua por parte de los habitantes para evitar falsas alertas. | Por evento | La población se convierten en sensores humanos, así corroborar la información digital.
Batería | Garantizar la operatividad de los dispositivos. | Cada 60 minutos | El consumo de energía es progresivo, por esta razón la lectura es horaria.
Estado de Conexión | Asegurar que los datos lleguen de forma inalámbrica a sus HUB centrales. | Cada paquete de datos liberado | Es crítico la sincronización con el SATI y la disponibilidad de la información en tiempo real.


## Definición de actuadores

Analizando el caso consideramos que podriamos contar con 3 tipos de actuadores.

Tipo de Actuador | Objetivo Principal | Ventajas | Desventajas | Escenario Ideal
-- | -- | -- | -- | --
Sonoro / Visual | Alerta inmediata en sitio | no requiere internet; óptima para alertar a gran parte de la población. | Alcance limitado por geografía del lugar. | Alerta Roja: Evacuación inmediata.
Digital (SMS/App) | Información detallada y masiva. | Permite enviar instrucciones  y rutas de evacuación. | Depende de la red celular (se cae en fuertes tormentas). | Alerta Amarilla: Prevención y seguimiento.

Acontinuación se detalla las especificaciones de los dispositivos, que podrian implementarse.

Dispositivo | Alcance ó Capacidad | Alimentación | Nivel de Ruido / Señal | Característica especial (Resistencia)
-- | -- | -- | -- | --
Sirena Electrónica | 500m a 2km (según potencia) | 12V DC (Solar) / 110V AC | 110 - 140 dB | IP66 (Alta resistencia)
Altavoz IP | 100m - 300m (Mensaje de voz) | PoE / 12V DC | 95 - 110 dB | IP65 (Exterior protegido)
Baliza LED | Visual (Línea de visión) | 12V DC / 24V DC | N/A (Alta lumínica) | IP67 (Sumergible/Lluvia)
Módulo GSM/IoT | Global (donde hay señal) | Batería Litio / Solar | Señal Digital | IP65 (Caja de conexión estanca)


## Definición de gateway: 

En nuestro caso, para cumplir con los requerimientos del SATI, el gateway debe contar con una conectividad LoRaWAN y 4G/LTE, así aseguramos la transmisión de la información en zonas montañosas, también debemos prever su funcionamiento ante fallas de red. Debe contar con las funcionalidades de Computación de borde (Edge Computing) para el preprocesamiento de datos y la activación de actuadores en condiciones adversas. Un factor clave es la protección que tenga ante las condiciones climáticas adversas donde trabajará el equipo. "certificación IP67" y por último contar con una muy buena eficiencia energética, con buena autonomía para el trabajo con paneles solares.

A continuación se detalla diferentes opciones de Gateway con las que se podría contar para este caso:

Marca / Modelo | Conectividad | Resistencia (IP) | Alimentación | Aplicación Recomendada
-- | -- | -- | -- | --
Kerlink iStation | LoRaWAN / 4G | IP67 (Total) | PoE / 12V DC | Redes municipales grandes.
Milesight UG67 | LoRaWAN / WiFi | IP67 | Solar / PoE | Monitoreo de cuencas extensas.
Teltonika TRB140 | 4G / Ethernet | IP30 (Requiere caja) | 9-30V DC | Puntos individuales (Solo nivel).
Davis EnviroMonitor | Celular / Propietario | IP65 | Solar Integrada | Uso agrícola y pluviometría.
RockREMOTE | Satelital (Iridium) | IP68 | 10-30V DC | Alta montaña sin señal celular.

