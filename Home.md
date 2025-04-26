# Integrantes  
- Esteban Forero
- Joel Alba
- Sebastían Gómez

# Resumen General

El presente informe expone una solución aproximada a un ecosistema IoT para la detección de los indencios forestales que ocurren en los cerros orientales de Bogotá, mediante un sistema de alarma. En este sentido, el objetivo del proyecto consistió en diseñar un prototipo funcional que abarcara distintos componentes como sensores, un sistema de procesamiento de información y actuadores, con el fin de brindar un monitoreo periodico de factores producto o característicos del fuego, como el humo y flamas, de modo que al detectar la presencia o un aumento en dichos indicadores, se activara una alarma que avisará el fenómeno y contribuyera a una evacuación de la zona. En la fase experimental se utilizaron elementos como un Arduino UNO, un display LCD 16x2 I2C, una bocina, sensores (temperatura, gas y flama), LEDs, entre otros. Finalmente, se cumplió con el propósito del laboratorio, al presentar una mecanismo funcional y aplicable a un entorno real.

# Motivación

Los incendios forestales son un factor altamente riesgoso en Chía, Cundinamarca. Según [1] existen 5011.10 ha de coberturas vegetales que se encuentran en alta susceptibilidad con respecto a los incendios forestales. En este sentido, el diseño de una solución que permita una automatización en la detección de incendios forestales, puede ser una gran oportunidad de impacto en el municipio, logrando causar una evacuación y acción apagaindendios inmediante, para conservar la biodiversidad del territorio e incluso las vidas de las comunidades que estén cercanas a dichas zonas vegetales, junto con sus respectivos hogares. Asimismo, el respectivo monitoreo de factores causantes de incendios forestales en zonas vegetales habilita la posibilidad de medidas preventivas.

# Justificación

La generación de un sistema de detección de alarma, que tenga la capacidad de capturar fenómenos relacionados al fuego (como la temperatura, el humo y la flama), puede ser crucial para salvaguardar las comunidades cercanas a coberturas vegetales y reducir el tiempo de proceder del equipo de bomberos, para extinguir el fuego. De este modo, la solución planteada en este informe es pertinente debido a que posee un sistema de adquisición de información a través de sensores, un apartado de procesamiento donde se tomarán desiciones a partir de los datos captados, y finalmente unos dispositivos actuadores, que brindarán información tanto del estado continuo de la cobertura vegetal, como alerta de peligro frente a un incendio forestal. Asimismo, la inclusión
de un servidor web resulta efectivo para la visualización de variables en tiempo real, ajuste de umbrales (temperatura y gas) y desactivación de alarmas de forma remota de forma local como remota. De este modo, la aplicación de la propuesta planteada tiene el potencial para solucionar y controlar la detección de incendios forestales de forma remota a nivel municipal.  

# Estructura de la Documentación

| **Sección**                          | **Subsección**                                      |
|--------------------------------------|----------------------------------------------------|
| 1. [Solución Propuesta](#solución-propuesta) | 1.1. [Restricciones de Diseño](#restricciones-de-diseño) |
|                                      | 1.2. [Arquitectura Propuesta](#arquitectura-propuesta)   |
|                                      | 1.3. [Desarrollo Teórico Modular](#desarrollo-teórico-modular) |
| 2. [Configuración Experimental, Resultados y Análisis](#configuración-experimental-resultados-y-análisis) | 2.1. [Configuración Experimental](#configuración-experimental) |
|                                      | 2.2. [Resultados y Análisis](#resultados-y-análisis) |
|                                      | 2.3. [Autoevaluación del Protocolo de Pruebas](#autoevaluación-del-protocolo-de-pruebas) |
| 3. [Conclusiones y Retos](#conclusiones-y-retos) | 3.1. [Conclusiones](#conclusiones) |
|                                      | 3.2. [Retos](#retos) |
| 4. [Referencias](#referencias)       | |
| 5. [Anexos](#anexos)                 | |
| 6. [Video](#video)                   | |
