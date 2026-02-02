## Interesados y Necesidades
* Habitantes de Maltería, Juanchito y Verdum: Alertas rápidas y confiables, entendibles (visual/sonora) y con instrucciones claras.
* Vigilantes de los dispositivos: Dispositivos fáciles de operar y mantener. Guías de calibración, autodiagnóstico y alarmas locales por umbrales. Fácil capacitación y soporte para reducir fallas y sostener el sistema en el tiempo.
* Alcaldía de Manizales: Gobernanza sobre el sistema IoT local, integrar datos comunitarios al monitoreo oficial, aumentar cobertura y accesibilidad de información, y mejorar coordinación multi-actor.
* Operadores del API SATI: Datos con calidad sobre fecha, ubicación e integridad. Un canal de integración estable.
* Organismos de respuesta: Señales tempranas confiables y trazabilidad (cuándo se detectó, quién reportó, qué estación), para activar protocolos.
## Requisitos funcionales de alto nivel del sistema IoT
| ID | Descripción |
|----|-------------|
| RF01 | El sistema debe medir continuamente el nivel del agua en puntos críticos de la quebrada |
| RF02 | El sistema debe medir continuamente la lluvia (intensidad/acumulado) en la cuenca o subcuencas | 
| RF03 | Cada estación debe registrar y enviar datos con fecha y ID/ubicación de estación |
| RF04 | Cada estación debe evaluar umbrales (Amarillo/Naranja/Rojo) configurables para activar alarmas |
| RF05 | El sistema debe permitir validación manual del nivel usando mira limnimétrica, y registrar observaciones humanas |
| RF06 | El sistema debe activar una alarma sonora física local cuando se supere un umbral (peligro para los locales) |
| RF07 | El sistema debe proveer interpretación visual inmediata mediante regletas de colores (mira limnimétrica) |
| RF08 | El sistema debe enviar notificaciones comunitarias (p. ej., WhatsApp/SMS/app) según el nivel de alerta y protocolo | 
| RF09 | El SATC debe consolidar datos (sensores + reportes ciudadanos) y enviarlos al SATI por un API | 
| RF10 | Las estaciones deben transmitir datos de forma inalámbrica a un punto central de procesamiento |
| RF11 | El sistema debe permitir que la comunidad (incluyendo escuelas) pueda configurar/programar sensores básicos con capacitación básica |
| RF12 | El sistema debe registrar eventos de mantenimiento, fallas y calibraciones (bitácora) |
| RF13 | El sistema debe soportar modo degradado/offline: almacenar localmente y reenviar cuando vuelva la conectividad |
| RF14 | El sistema debe exponer un módulo de integración (adaptador) que gestione autenticación, reintentos y colas cuando el SATI no esté disponible |


## Requisitos de calidad de alto nivel del Sistema IoT
| ID | Atributo | Descripción |
|----|----------|-------------|
| RC01 | Disponibilidad | Operar permanentemente; la institucionalidad busca monitoreo continuo y acceso oportuno |
| RC02 | Autonomía | Tolerancia a fallas de energía/red; reintentos y almacenamiento local por zonas de difícil acceso |
| RC03 | Eficiencia Energética | Autonomía en condiciones climáticas adversas; ideal con baterías/solar |
| RC04 | Robustez | Resistencia por parte de los dispositivos antes el clima lluvioso, sol constante y posibles inundaciones |
| RC05 | Mantenibilidad | Hardware económico, modular, reparable con piezas locales |
| RC06 | Usabilidad | Interfaces simples, interpretables (alarma sonora + regletas), pensadas para no expertos | 
| RC07 | Interoperabilidad | Integración estable con SATI y formatos de datos consistentes |
| RC08 | Calidad de datos | Sensores + reportes humanos requieren validación cruzada (mira limnimétrica) y metadatos |
| RC09 | Seguridad | Mitigar manipulaciones/alertas falsas (roles, auditoría) |
| RC10 | Escalabilidad | Posibilidad de agregar más estaciones/observadores con mínima reconfiguración | 


## Historias de arquitectura IoT (esenciales)

| ID | Prioridad | Atributo de Calidad | Requisito Funcional | Descripción |
|----|-----------|---------------------|---------------------|-------------|
| HA01 | Alta | RC06 Usabilidad | RF04, RF06, RF07 | **Cuando** el sensor de nivel detecta que el agua supera un umbral configurado (Amarillo/Naranja/Rojo) **Dado que** cada estación tiene alarmas sonoras físicas y señalización visual (mira limnimétrica) **Yo como** habitante **Quiero** que se active la alarma sonora local y el estado de riesgo sea entendible visualmente **Y debe suceder** que la alarma se active en ≤ 5 segundos desde la detección y el estado quede visible hasta que el nivel baje de umbral por 2 lecturas consecutivas |
| HA02 | Alta | RC02 Autonomía/Resiliencia | RF10, RF13 | **Cuando** la estación intenta transmitir datos al punto central **Dado que** el sistema debe operar en zonas de difícil acceso y enviar datos de forma inalámbrica, donde la conectividad puede fallar **Yo como** administrador del SATC **Quiero** que no se pierdan datos si se cae la red **Y debe suceder** que la estación almacene localmente ≥ 24 horas y reenvíe automáticamente al restablecer conexión, con 0% de pérdida validada por confirmación (ACK) |
| HA03 | Alta | RC07 Interoperabilidad + RC08 Calidad de datos | RF03, RF09 | **Cuando** el SATC consolida datos (sensores + reportes ciudadanos) para compartirlos con el SATI **Dado que** el SATI ofrece un API y el SATC debe integrarse enviando información precisa y consolidada **Yo como** operador del API SATI / integrador institucional **Quiero** recibir datos consistentes con fecha/hora, estación, ubicación e integridad **Y debe suceder** que ≥ 99% de mensajes cumplan esquema (campos obligatorios) y sean aceptados por el API sin errores de validación |
| HA04 | Media | RC01 Disponibilidad + RC02 Resiliencia | RF14, RF09 | **Cuando** el SATC intenta enviar información al SATI y el API responde error/timeout **Dado que** el SATC debe integrarse con SATI sin que una falla externa detenga el flujo de datos comunitario **Yo como** integrador del SATC **Quiero** que el adaptador maneje colas y reintentos sin perder información **Y debe suceder** que el mensaje quede en cola con reintentos exponenciales y se entregue ≤ 10 minutos después de que el API vuelva, con confirmación (ACK) |
| HA05 | Alta | RC03 Eficiencia energética | RF01, RF02, RF04 | **Cuando** la estación opera continuamente midiendo nivel y lluvia **Dado que** los dispositivos deben ser de bajo consumo para garantizar operación en lluvias intensas, sol constante y posibles inundaciones **Yo como** administrador comunitario del SATC **Quiero** que el dispositivo administre energía sin perder capacidad de alertar por umbrales **Y debe suceder** que la estación mantenga autonomía mínima de 72 horas sin energía externa y, si batería < 15%, reduzca solo frecuencia de transmisión (no medición ni alarma) para conservar la detección de umbrales |
| HA06 | Baja | RC08 Calidad de datos + RC09 Seguridad | RF05, RF12 | **Cuando** el observador contrasta lectura del sensor con la mira limnimétrica y registra una observación manual **Dado que** los habitantes actúan como sensores humanos y deben existir miras limnimétricas para validación visual/manual del nivel **Yo como** observador comunitario **Quiero** registrar una observación manual con trazabilidad (quién/cuándo) **Y debe suceder** que discrepancias > ±10 cm se marquen como “dato sospechoso”, se registre auditoría (usuario/fecha) y quede historial de ajustes en la bitácora. |
| HA07 | Alta | RC06 Usabilidad + RC01 Disponibilidad | RF08 | **Cuando** el sistema cambia a estado Naranja o Rojo por umbral de nivel/lluvia **Dado que** el SATC usa canales comunitarios (p. ej., WhatsApp/SMS/app) para comunicación rápida y confiable **Yo como** habitante en zona de riesgo **Quiero** recibir una notificación clara con el nivel de alerta y la instrucción de acción **Y debe suceder** que la notificación salga ≤ 30 segundos desde el cambio de estado e incluya: nivel, ubicación, fecha y recomendación (p. ej. evacuación parcial/total). |
| HA08 | Baja | RC05 Mantenibilidad | RF12 | **Cuando** un sensor (nivel/lluvia) falla o requiere calibración/mantenimiento **Dado que** el hardware debe ser económico, fácil de ensamblar y permitir reparaciones rápidas con piezas del mercado local **Yo como** vigilante del dispositivo / técnico comunitario **Quiero** poder reemplazar el componente y dejar evidencia de la intervención **Y debe suceder** que el reemplazo se complete ≤ 60 minutos y el sistema registre en bitácora: componente, fecha/hora, responsable y resultado (ok/falla) |
| HA09 | Media | RC04 Robustez | RF10, RF01, RF02 | **Cuando** la estación opera durante eventos de lluvia y alta humedad **Dado que** el sistema debe operar en una cuenca con riesgo de crecientes/inundaciones **Yo como** administrador del SATC **Quiero** que la estación siga midiendo y transmitiendo sin fallas frecuentes **Y debe suceder** que la estación mantenga operación sin reinicios no controlados (máx. 1 reinicio/mes) y reporte “estado de salud” (batería/conectividad/sensor) periódicamente |
| HA10 | Media | RC10 Escalabilidad | RF10, RF09 | **Cuando** se agregan nuevas estaciones/observadores en más puntos de la cuenca **Dado que** se busca aumentar cobertura del monitoreo comunitario en varios sectores **Yo como** administrador del SATC **Quiero** que el sistema reciba más datos concurrentes sin pérdida **Y debe suceder** que al duplicar estaciones, la latencia de ingesta sea ≤ 5 segundos por dato y la pérdida sea 0% durante picos (usando colas/ACK) |
| HA11 | Baja | RC06 Usabilidad | RF11 | **Cuando** una escuela o voluntario configura una estación tras capacitación **Dado que** la comunidad (incluyendo escuelas) debe poder programar y operar sensores básicos después de capacitación técnica **Yo como** estudiante/voluntario comunitario **Quiero** configurar ID, conectividad y umbrales básicos sin ser experto **Y debe suceder** que la configuración inicial se complete ≤ 20 minutos con una guía y una verificación automática (prueba de envío + prueba de alarma) |