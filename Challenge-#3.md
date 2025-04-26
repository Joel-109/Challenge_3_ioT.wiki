# 1. Solución Propuesta

## 1.1 Restricciones de Diseño 

Existen muchas limitaciones al idear soluciones en un mundo donde los factores que nos rodean cambian constantemente. Dado esto, la implementación de un sistema de detección de alarmas forestales puede enfrentar ciertas limitaciones, resumidas a continuación:

- Económica: En la actualidad existen un sin fin de microcontroladores que cuentan con una gran variedad de funcionalidades. No obstante, el factor monetario es característico en la selección de dicho dispositivo. En este sentido, la ESP32 presenta un balance adecuado entre los requerimientos del sistema y el factor monetario, debido a su bajo precio a comparación de microcontroladores de alta gama.

- Escalabilidad: La solución propuesta se enfoca en el funcionamiento del prototipo en un árbol. Sin embargo, la implementación de cada dispositivo para cada árbol puede resultar ser un factor complejo y no ventajoso. Por tanto, el número de dispositivos y su ubicación debe ser estratégica para capturar de manera precisa los factores medidos.

- Velocidad: Dado que la ESP32 no es un microcontrolador de alta gama, posee ciertas limitaciones en cuanto al número de solicitudes que puede recibir. Por tanto, se tuvó que seleccionar un tiempo preciso para que se enviará la información.

### Establecimiento de Umbrales para la Detección de Gases

El sensor MQ-2 es ampliamente utilizado en sistemas de detección de incendios y monitoreo ambiental debido a su sensibilidad a gases inflamables y humo. En diversos proyectos de detección de incendios forestales basados en IoT, se han utilizado umbrales de referencia cercanos a **400 unidades en la lectura analógica**, como punto de partida para la detección de gases. 

Sin embargo, es fundamental destacar que este valor debe **ajustarse durante la fase de testeo en el ambiente específico** donde se instalará el sensor, ya que **factores ambientales como la temperatura, la humedad y la concentración base de gases** afectan su comportamiento. Por esta razón, se recomienda realizar una **calibración en campo** para determinar un umbral preciso y confiable, reduciendo así los falsos positivos y asegurando una respuesta adecuada del sistema [2].

## 1.2. Arquitectura Propuesta

En lo que concierne a la arquitectura planteada, a continuación se exponen los distintos módulos que generalizan la propuesta:

- **Módulo de Sensores**: Compuesto por sensores de temperatura (DS180b120), gas(MQ-2) y llama, encargados de monitorear las condiciones ambientales, donde el sensor de flama transimitrá información en forma de señal digital, el sensor de gas señales análogas y el sensor de temperatura transmitirá datos usando el protocolo OneWire.

- **Módulo de Procesamiento**: Consiste en la etapa de recepción, procesamiento y toma de desiciones a partir de los datos adquiridos. En este sentido, el Hardware del modulo corresponderá a una ESP32 (WROOM-32), que recibirá señales tanto digitales como análogas en sus distintos puertos. Del mismo modo, dicho dispositivo contendrá un programa que actuará constantemente, enviando información al display LCD por I2C o enviando señales digitales para activar el piezo buzzer y el LED RGB. Finalmente, dicho componente simulará un servidor web, de manera que constantemente estará respondiendo solicitudes del módulo de monitoreo, encontrando información de las variables y tipo de riesgo de incendio forestal del entorno (bajo, moderado, alto).

- **Módulo de Monitoreo**: Este apartado corresponderá a los distintos dispositivos conectados a la WLAN de la alcaldia, que tendrán la posibilidad de observar los factores de los bosques forestales y el riesgo frente a incendios en tiempo real mediante una página web. De igual manera, dichos aparatos tendrán la potestad de controlar remotamente factores como el umbral de gas, cambio de temperatura repentino y la desactivación de alarmas.
- **Módulo de Monitoreo**: Este módulo es el encargado de mostrar señales tanto visuales como auditivas, con respecto a la detección de incendios forestales. De esta manera, el display LCD mostrará los valores de temperatura y gas del ambiente, el LED RGB indicará uno de los 3 estados de la alarma y el piezzo buzzer sonará frente a la detección absoluta de un incendio forestal.



![Diagrama de arquitectura del sistema IoT](https://github.com/Joel-109/Challenge_2_IoT/blob/main/Diagrama_de_Bloques_Challenge2_IoT.png?raw=true)

## 1.3 Desarrollo Teórico Modular
### 1.3 Desarrollo Teórico Modular

En esta sección, se describe el desarrollo teórico modular del sistema IoT para la detección de incendios forestales, con un enfoque en el flujo del programa y su representación en el diagrama de flujo UML. Este diseño modular organiza el sistema en tareas paralelas que interactúan de manera coordinada para garantizar la monitorización y control en tiempo real. A continuación, se detalla cómo el flujo del programa está estructurado y cómo las tareas se relacionan entre sí.

---

#### Arquitectura Modular y Flujo del Programa

El sistema utiliza una arquitectura modular basada en un microcontrolador ESP32, diseñado para ejecutar múltiples tareas en paralelo. Estas tareas incluyen la lectura de sensores, la actualización del display, la gestión de alarmas y el control remoto vía web. El diagrama UML representa este flujo, mostrando la inicialización del hardware, la creación de tareas y su operación continua. Las tareas se comunican mediante señales (como `SENSOR_VALS_SIGNAL` y `RISK_SIGNAL`) y usan mutexes (como `CONFIG` y `VALUE_HISTORY`) para sincronizar el acceso a datos compartidos.

![Diagrama UML](https://github.com/Joel-109/Challenge_2_IoT/blob/main/Diagrama_UML.jpeg?raw=true)

Este diagrama de flujo muestra cómo las tareas operan simultáneamente, cada una con un propósito específico, y cómo el programa fluye a través de señales y sincronización para mantener la coherencia de los datos.

---

#### Flujo Detallado del Programa

El flujo del programa se divide en etapas clave, desde la inicialización hasta la ejecución continua de las tareas. A continuación, se explica cada etapa:

**1. Inicialización del Sistema**

- **Configuración del Hardware:**  
  Se inicializan los pines GPIO para sensores (temperatura, gas, llama), actuadores (LEDs, buzzer), el display LCD, el módulo Wi-Fi y el servidor web.

- **Creación de Tareas:**  
  Se lanzan tareas asíncronas que se ejecutan en paralelo en los núcleos del ESP32, cada una dedicada a una función específica.

**Flujo:**  
- Encendido → Configuración del hardware → Creación de tareas → Ejecución paralela de tareas.

---

**2. Sensor Reader Task: Recolección de Datos**

- **Bucle Continuo:**  
  - Lee los sensores cada 100 ms.
  - Empaqueta los datos en un objeto `SensorValues`.
  - Envía los datos a través de `SENSOR_VALS_SIGNAL`.
  - Espera 100 ms antes de repetir.

- **Rol en el Flujo:**  
  Actúa como la fuente de datos del sistema, iniciando el flujo al proporcionar lecturas frescas para las demás tareas.

**Flujo:**  
- Leer sensores → Empaquetar datos → Enviar `SENSOR_VALS_SIGNAL` → Esperar 100 ms → Repetir.

---

**3. Display Task: Procesamiento y Visualización**

- **Bucle Continuo:**  
  - Espera `SENSOR_VALS_SIGNAL`.
  - Bloquea el mutex `CONFIG` para leer la configuración (e.g., umbrales).
  - Actualiza el display LCD con los valores de sensores.
  - Calcula el nivel de riesgo (Bajo, Moderado, Alto) y lo envía vía `RISK_SIGNAL`.
  - Gestiona el historial de datos bloqueando `VALUE_HISTORY` cuando es necesario.

- **Rol en el Flujo:**  
  Procesa los datos recibidos, los muestra al usuario y pasa el nivel de riesgo a la siguiente tarea.

**Flujo:**  
- Esperar `SENSOR_VALS_SIGNAL` → Bloquear `CONFIG` → Actualizar LCD → Calcular riesgo → Enviar `RISK_SIGNAL` → Gestionar historial → Repetir.

---

**4. Alarms Task: Respuesta Inmediata**

- **Bucle Continuo:**  
  - Espera `RISK_SIGNAL`.
  - Ajusta los actuadores (LED RGB y buzzer) según el nivel de riesgo:
    - Bajo: LED verde, buzzer apagado.
    - Moderado: LED azul, buzzer apagado.
    - Alto: LED rojo, buzzer encendido.

- **Rol en el Flujo:**  
  Finaliza el flujo de respuesta local, proporcionando alertas inmediatas basadas en el riesgo calculado.

**Flujo:**  
- Esperar `RISK_SIGNAL` → Configurar LEDs y buzzer → Repetir.

---

**5. Web Tasks: Interacción Remota**

- **Bucle Continuo:**  
  - Escucha solicitudes HTTP.
  - Procesa rutas como:
    - `GET /values/now`: Usa `SENSOR_VALS_SIGNAL` y `RISK_SIGNAL` para datos en tiempo real.
    - `GET /values/history`: Bloquea `VALUE_HISTORY` para enviar el historial.
    - `POST /config`: Bloquea `CONFIG` para actualizar la configuración.

- **Rol en el Flujo:**  
  Extiende el flujo del programa al ámbito remoto, permitiendo monitoreo y control desde un cliente web.

**Flujo:**  
- Esperar solicitud HTTP → Procesar solicitud (usar señales/mutexes) → Enviar respuesta → Repetir.

---

#### Relación con el Diagrama de Flujo

El "Desarrollo Teórico Modular" está íntimamente ligado al diagrama de flujo UML, que visualiza cómo:
- **El programa inicia** con la configuración y creación de tareas.
- **Las tareas fluyen en paralelo**, cada una con un bucle continuo.
- **Las señales conectan las tareas**, permitiendo que los datos fluyan de la lectura de sensores al procesamiento, las alarmas y la interfaz web.
- **Los mutexes aseguran la integridad**, controlando el acceso a recursos compartidos en este flujo.

Por ejemplo, el flujo secuencial típico sería:  
- Sensor Reader Task genera datos → Display Task los procesa y calcula riesgo → Alarms Task activa alertas → Web Tasks responden a solicitudes remotas.