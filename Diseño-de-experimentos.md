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