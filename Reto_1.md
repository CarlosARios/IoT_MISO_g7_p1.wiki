## Interesados y Necesidades
* Habitantes de Maltería, Juanchito y Verdum: Alertas rápidas y confiables, entendibles (visual/sonora) y con instrucciones claras.
* Vigilantes de los dispositivos: Dispositivos fáciles de operar y mantener. Guías de calibración, autodiagnóstico y alarmas locales por umbrales. Fácil capacitación y soporte para reducir fallas y sostener el sistema en el tiempo.
* Alcaldía de Manizales: Gobernanza sobre el sistema IoT local, integrar datos comunitarios al monitoreo oficial, aumentar cobertura y accesibilidad de información, y mejorar coordinación multi-actor.
* Operadores del API SATI: Datos con calidad sobre fecha, ubicación e integridad. Un canal de integración estable.
* Organismos de respuesta: Señales tempranas confiables y trazabilidad (cuándo se detectó, quién reportó, qué estación), para activar protocolos.
## Requisitos funcionales de alto nivel del sistema IoT
| ID | Descripción |
|---|--|
| RF01 | El sistema debe medir continuamente el nivel del agua en puntos críticos de la quebrada. |
| RF02 | El sistema debe medir continuamente la lluvia (intensidad/acumulado) en la cuenca o subcuencas. | 
| RF03 | Cada estación debe registrar y enviar datos con fecha y ID/ubicación de estación. |
| RF04 | Cada estación debe evaluar umbrales (Amarillo/Naranja/Rojo) configurables para activar alarmas. |
| RF05 | El sistema debe permitir validación manual del nivel usando mira limnimétrica, y registrar observaciones humanas. |
| RF06 | El sistema debe activar una alarma sonora física local cuando se supere un umbral (peligro para los locales). |
| RF07 | El sistema debe proveer interpretación visual inmediata mediante regletas de colores (mira limnimétrica). |
| RF08 | El sistema debe enviar notificaciones comunitarias (p. ej., WhatsApp/SMS/app) según el nivel de alerta y protocolo. | 
| RF09 | El SATC debe consolidar datos (sensores + reportes ciudadanos) y enviarlos al SATI por un API. | 
| RF10 | Las estaciones deben transmitir datos de forma inalámbrica a un punto central de procesamiento. |
| RF11 | El sistema debe permitir que la comunidad (incluyendo escuelas) pueda configurar/programar sensores básicos con capacitación básica. |
| RF12 | El sistema debe registrar eventos de mantenimiento, fallas y calibraciones (bitácora). |
| RF13 | El sistema debe soportar modo degradado/offline: almacenar localmente y reenviar cuando vuelva la conectividad. |
| RF14 | El sistema debe exponer un módulo de integración (adaptador) que gestione autenticación, reintentos y colas cuando el SATI no esté disponible. |
## Requisitos de calidad de alto nivel del Sistema IoT
## Historias de arquitectura IoT