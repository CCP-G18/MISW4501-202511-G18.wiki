# Diseño de Experimentos

## 1. **Seguridad**

### EC01 - Transacción con Datos Inconsistentes
**Objetivo:** Verificar que el módulo de seguridad detecte y bloquee automáticamente transacciones con datos inconsistentes en menos de 2 segundos.

#### Metodología:
- Utilizar herramientas de pruebas de seguridad como **OWASP ZAP** o **Burp Suite** para generar transacciones maliciosas con datos inconsistentes.
- Simular intentos de manipulación en parámetros críticos (e.g., monto de transacción, datos de autenticación).
- Medir el tiempo de respuesta desde la detección hasta el bloqueo de la transacción.

#### Criterios de éxito:
- Bloqueo automático en menos de 2 segundos sin impacto en la experiencia de usuario.

#### Frecuencia:
- Realizar pruebas antes de cada despliegue que incluya cambios en el módulo de seguridad.

---

### EC02 - Ataque Automatizado con 1000 Intentos por Minuto
**Objetivo:** Evaluar la capacidad del sistema para identificar y bloquear intentos de fraude a gran escala en menos de 2 segundos por intento sin afectar el rendimiento.

#### Metodología:
- Utilizar herramientas de simulación de tráfico como **Gatling** o **JMeter** para generar 1000 solicitudes sospechosas por minuto.
- Configurar múltiples hilos para simular ataques distribuidos (e.g., ataques de fuerza bruta o DDoS).
- Medir el tiempo de detección y bloqueo por cada intento.
- Monitorear el desempeño general del sistema (uso de CPU, memoria y tiempo de respuesta).

#### Criterios de éxito:
- Bloqueo en menos de 2 segundos por intento sin degradación del desempeño.

#### Frecuencia:
- Realizar pruebas antes de eventos de alta demanda y despliegues de seguridad.

---

## 2. **Latencia**

### EC13 - Registro de Pedido en Operación Normal
**Objetivo:** Asegurar que el cálculo de tiempo de entrega y la notificación se completen en menos de 2 segundos en condiciones normales.

#### Metodología:
- Utilizar herramientas de pruebas de rendimiento como **Postman** o **JMeter** para simular el registro de pedidos.
- Realizar pruebas con diferentes volúmenes de datos (e.g., 10, 50, y 100 pedidos por minuto).
- Medir el tiempo total desde el registro del pedido hasta la notificación al vendedor.

#### Criterios de éxito:
- Operación completada en menos de 2 segundos en el 95% de los casos.

#### Frecuencia:
- Realizar pruebas en cada iteración de desarrollo y despliegue.

---

### EC14 - Registro de Pedido en Alta Demanda
**Objetivo:** Validar que el cálculo de tiempo de entrega y la notificación se completen en menos de 2 segundos durante eventos de alta demanda.

#### Metodología:
- Utilizar **Gatling** o **Locust** para simular un evento de alta demanda (e.g., Black Friday) con múltiples solicitudes simultáneas.
- Escalar el tráfico gradualmente hasta alcanzar la carga máxima esperada.
- Medir la latencia bajo diferentes niveles de carga (e.g., 500, 1000, y 2000 pedidos por minuto).
- Evaluar el impacto en la experiencia del usuario (e.g., tiempos de espera y errores).

#### Criterios de éxito:
- Operación completada en menos de 2 segundos en el 90% de los casos bajo alta demanda.

#### Frecuencia:
- Realizar pruebas antes de eventos críticos y campañas de marketing.

---