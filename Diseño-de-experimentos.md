# Diseño de Experimentos
[Visión de arquitectura refinada](https://uniandes-my.sharepoint.com/:p:/g/personal/ja_parrar12_uniandes_edu_co/EQXqjUJFu39Pgy3K_7tFsJYBPeGRoNq45C1SjNvBcwTcGw?e=5Cco05)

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
- **Tiempo estimado:** 6 horas para configurar el algoritmo asociado a la prueba.
- **Desarrolladores:** 4 personas para validar los resultados y realizar ajustes.

#### Hipótesis de diseño
- Punto de sensibilidad: El componente debe validar la información de entrada, teniendo en cuenta que la mayoría de validaciones se hacen desde el front, y cualquier dato que no concuerde con la validación del front podría considerarse como sospechoso.

#### Historia de arquitectura asociada
* GPF-71 Detección de operación sospechosa
 

#### Nivel de incertidumbre: Media-Alta

#### Tácticas de arquitectura asociadas al experimento
* **Resistencia de ataque - Validar entradas**: Validar que la entrada del formulario tenga valores correctos, y no un posible SQL injection, o valores inconsistentes. El pedido hará uso del componente validador para que revise todo esto, y retornara si es valida la entrada o se debe bloquear para evitar la continuidad de la transacción. Con esta táctica validamos la legitimidad de las entradas.

## **Informe de Resultados del Experimento**

Durante el experimento, se realizaron múltiples pruebas utilizando datos inconsistentes en las transacciones. Los resultados fueron los siguientes:
- **Tiempo de bloqueo de transacciones:** Todas las transacciones fueron bloqueadas correctamente en menos de 2 segundos.
- **Eficiencia del algoritmo:** El sistema detectó y bloqueó todos los intentos de transacciones con datos inconsistentes sin errores.
- **Tasa de falsos positivos:** No se registraron falsos positivos durante la ejecución de las pruebas.

#### Evaluación de los Resultados
Los resultados cumplen con la respuesta esperada y los objetivos del experimento, demostrando que el sistema es capaz de detectar y bloquear transacciones con datos inconsistentes de manera rápida y eficiente.

#### Conclusiones Principales
- El experimento fue **exitoso**, ya que el sistema logró bloquear todas las transacciones con datos inconsistentes en menos de 2 segundos, como se había anticipado en el diseño del experimento.
- El tiempo de respuesta del sistema fue óptimo y cumplió con los requisitos establecidos.
- La implementación de la arquitectura, en particular el algoritmo de validación de entradas y las tácticas de seguridad asociadas, demostró ser efectiva en la prevención de transacciones fraudulentas.
![image](https://github.com/user-attachments/assets/b3447cee-dcdf-4f30-9c40-f3ed7e07fa8d)

---

## 2. **Latencia**

### EC13 - Registro de Pedido en Operación Normal
**Propósito:** Asegurar que el módulo de cálculo de entrega y notificación responda en menos de 2 segundos en condiciones normales de operación, garantizando una experiencia de usuario fluida.

#### Estímulo:
- Registro de un nuevo pedido en la aplicación móvil.

#### Respuesta esperada:
- El cálculo del tiempo de entrega y la notificación al vendedor deben completarse en menos de 2 segundos.

#### Tecnologías asociadas:
- **Postman** o **JMeter** para la simulación de solicitudes.
- Implementación del experimento con el lenguaje de programación Python y su framework Flask.
- Base de datos local gestionada con PostgreSQL.
- Desarrollo basado en contenedores utilizando Docker para la implementación y gestión.
- Implementación de una cola de mensajería utilizando **Redis**

#### Interpretación de resultados:
- Si la operación se completa en menos de 2 segundos en el 95% de los casos, el experimento es exitoso.
- Si el tiempo de respuesta supera los 2 segundos, se deben investigar cuellos de botella en la infraestructura o la lógica del cálculo.
- Si el tiempo de respuesta excede los 4 segundos, será necesario ajustar la configuración de la cola de mensajería para optimizar su rendimiento en solicitudes asincrónicas.

#### Esfuerzo asociado:
- **Tiempo estimado:** 6 horas implementar el experimento y realizar pruebas con diferentes volúmenes de pedidos.
- **Desarrolladores:** 4 persona para la implementación del experimento, la ejecución de las pruebas y revisar el rendimiento.

#### Hipótesis de diseño
- Punto de sensibilidad: El componente de cálculo de entrega de pedido debe procesar y enviar al componente de notificación todos los pedidos que deben ser notificados

#### Historia de arquitectura asociada
* GPF-62  Creación de pedidos en línea

#### Nivel de incertidumbre: Media-Alta

#### Tácticas de arquitectura asociadas al experimento
* **Control de demanda de recurso - Limitar el evento de respuesta**: El componente de cálculo de entrega de pedido colocará en una cola los mensajes que deben ser notificados, de tal forma que el componente de Notificación pueda hacer el envío sin tener un cuello de botella.

## **Informe de Resultados del Experimento**

Durante el experimento, se realizaron múltiples pruebas de registro de pedidos, con variaciones en el volumen de pedidos. Los resultados fueron los siguientes:
- **Tiempo de respuesta:** El cálculo del tiempo de entrega y la notificación al vendedor fueron completados en menos de 2 segundos en el 100% de los casos (30 peticiones en 10 segundos).
- **Rendimiento del sistema:** La cola de mensajería permitió que el sistema gestionara eficientemente el flujo de notificaciones sin generar cuellos de botella.
- **Tasa de éxito:** En el 95% de las pruebas, el sistema completó la operación dentro del tiempo esperado (menos de 2 segundos).

#### Evaluación de los Resultados

Los resultados cumplen con la respuesta esperada y los objetivos del experimento. La implementación de Redis para la mensajería asincrónica demostró ser eficaz para manejar grandes volúmenes de pedidos sin impactar en el rendimiento del sistema.

#### Conclusiones Principales
- El experimento fue **exitoso**, ya que el sistema logró procesar y notificar todos los pedidos en menos de 2 segundos en el 100% de los casos.
- El uso de la cola para gestionar las notificaciones asincrónicas fue fundamental para evitar cuellos de botella y asegurar una experiencia de usuario fluida.
- El tiempo de respuesta del sistema fue óptimo y cumplió con los requisitos establecidos para la operación normal.
![image](https://github.com/user-attachments/assets/9b3a3549-49be-4656-a204-1e033c385f9c)

