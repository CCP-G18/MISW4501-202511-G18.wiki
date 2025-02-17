# Diseño de Experimentos

## 1. **Seguridad**

### EC01 - Transacción con Datos Inconsistentes
**Propósito:** Asegurar que el sistema sea capaz de detectar y bloquear automáticamente las transacciones con datos inconsistentes, garantizando así tanto la seguridad del sistema como la protección de los datos sensibles. Este proceso de detección y bloqueo se limitará al módulo de registro de pedidos.

#### Estímulo:
- Intento de realizar una transacción con datos inconsistentes.

#### Respuesta esperada:
- La transacción debe ser detectada y bloqueada automáticamente en menos de 2 segundos.

#### Tecnologías asociadas:
- Implementación del experimento con el lenguaje de programación Python y su framework Flask.
- Base de datos local gestionada con PostgreSQL.
- Desarrollo basado en contenedores utilizando Docker para la implementación y gestión.
- **Postman** para el envío de la transacción.
- Algoritmo enfocado en la detección y bloqueo de transacciones con datos inconsistentes.

#### Interpretación de resultados:
- Si el sistema bloquea la transacción en menos de 2 segundos, el experimento es exitoso.
- Si la detección demora más de 2 segundos o no se bloquea la transacción, el sistema debe ser revisado y mejorado en cuanto a su tiempo de respuesta y eficacia de bloqueo.

#### Esfuerzo asociado:
- **Tiempo estimado:** 3-4 horas para configurar el algoritmo asociado a la prueba.
- **Desarrolladores:** 4 personas para validar los resultados y realizar ajustes.

---

### EC02 - Ataque Automatizado con 1000 Intentos por Minuto
**Propósito:** Evaluar la capacidad del sistema para manejar ataques automatizados (DDoS o intentos de fraude masivos), manteniendo su rendimiento y protegiendo al sistema contra transacciones fraudulentas.

#### Estímulo:
- Generación de 1000 intentos de transacción sospechosa por minuto de un atacante automatizado.

#### Respuesta esperada:
- El sistema debe identificar y bloquear los intentos de fraude en menos de 2 segundos sin afectar el rendimiento general.

#### Tecnologías asociadas:
- **Gatling**, **JMeter** o **Locust** (para generar múltiples solicitudes simultáneas).
- **Firewalls de aplicaciones web (WAF)** y **Sistemas de detección de intrusos (IDS/IPS)**.
- **Algoritmos de detección de fraude** implementados en el módulo de seguridad.

#### Interpretación de resultados:
- Si el sistema identifica y bloquea los intentos de fraude en menos de 2 segundos por intento y el rendimiento del sistema no se ve afectado, el experimento es exitoso.
- Si la latencia aumenta o el sistema no logra bloquear los intentos, se debe optimizar el rendimiento de los módulos de seguridad.

#### Esfuerzo asociado:
- **Tiempo estimado:** 5-8 horas para configurar las herramientas y ejecutar las pruebas.
- **Desarrolladores de seguridad:** 1-2 personas.
- **Frecuencia:** Al menos una vez por trimestre o antes de grandes actualizaciones de seguridad.

---

## 2. **Latencia**

### EC13 - Registro de Pedido en Operación Normal
**Propósito:** Asegurar que el módulo de cálculo de entrega y notificación responda en menos de 2 segundos en condiciones normales de operación, garantizando una experiencia de usuario fluida.

#### Estímulo:
- Registro de un nuevo pedido en la aplicación móvil.

#### Respuesta esperada:
- El cálculo del tiempo de entrega y la notificación al vendedor deben completarse en menos de 2 segundos.

#### Tecnologías asociadas:
- **Postman** o **JMeter** (para la simulación de solicitudes).
- **Módulo de Cálculo de Entrega** (algoritmo de cálculo de tiempos de entrega).
- **Sistema de notificación** (para el envío de alertas al vendedor).

#### Interpretación de resultados:
- Si la operación se completa en menos de 2 segundos en el 95% de los casos, el experimento es exitoso.
- Si el tiempo de respuesta supera los 2 segundos, se deben investigar cuellos de botella en la infraestructura o la lógica del cálculo.

#### Esfuerzo asociado:
- **Tiempo estimado:** 2-3 horas para realizar pruebas con diferentes volúmenes de pedidos.
- **Desarrolladores:** 1 persona para ejecutar las pruebas y revisar el rendimiento.
- **Frecuencia:** En cada despliegue o iteración de nuevas características.

---

### EC14 - Registro de Pedido en Alta Demanda
**Propósito:** Validar que el sistema pueda procesar pedidos rápidamente, incluso durante picos de demanda (por ejemplo, Black Friday), sin comprometer la experiencia del usuario.

#### Estímulo:
- Registro de un nuevo pedido en la aplicación móvil durante un evento de alta demanda.

#### Respuesta esperada:
- El cálculo de tiempo de entrega y la notificación deben completarse en menos de 2 segundos, incluso durante picos de alta demanda.

#### Tecnologías asociadas:
- **Gatling** o **Locust** (para generar carga de trabajo masiva).
- **Balanceo de carga** (para distribuir las solicitudes entre servidores).
- **Módulo de Cálculo de Entrega** (para procesar las solicitudes rápidamente bajo carga).

#### Interpretación de resultados:
- Si la operación se completa en menos de 2 segundos en el 90% de las solicitudes, incluso con cargas altas, el experimento es exitoso.
- Si la latencia se incrementa significativamente durante el pico de carga, se deben revisar el balanceo de carga y la optimización de los algoritmos.

#### Esfuerzo asociado:
- **Tiempo estimado:** 4-6 horas para configurar el entorno de alta demanda y ejecutar las pruebas.
- **Desarrolladores:** 2 personas (una para configurar las pruebas de carga, otra para analizar los resultados y optimizar el sistema).
- **Frecuencia:** Antes de eventos de alta demanda y para realizar validaciones de escalabilidad.

---