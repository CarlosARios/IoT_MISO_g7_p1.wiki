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




Se espera que en este aparte se presente un análisis de las necesidades de información del sistema IoT y la definición de la frecuencia de muestreo para cada uno de los sensores y el tiempo para el envío de los datos a la aplicación.

## Definición de actuadores
Esta sección debe presentar un análisis comparativo de los posibles actuadores disponibles en el mercado para la intervención en el sistema de IoT y elegir el que consideran más adecuado para la solución que están proponiendo. 

## Definición de gateway: 
Esta sección debe presentar un análisis comparativo de los posibles gateways disponibles en el mercado para la mediación en la comunicación de los dispositivos de borde e Internet; recuerde que adicional a la labor de comunicaciones; otro criterio para la selección de este dispositivo puede ser el definir si este va a realizar operaciones adicionales como el preprocesamiento o cifrado de datos, entre otros. 