# Objetivos
* Crecimiento del 3% anual por los siguientes 4 años
* Reducir los costos de USD$800.000 en un 10% en los siguientes dos años
* Reducir las pérdidas por perecederos vencidos de USD$450.000 al año en un 60% para el siguiente año
* Reducir costos operativos en un 10% en dos años.
* Reducir en un 60% las pérdidas por productos perecederos en un año.
* Reducir en un 25% el tiempo de gestión de inventarios en bodegas en un año.
* Reducir en un 40% los tiempos de espera para la confirmación de pedidos en un año.

# Restricciones
## Restricciones de negocio
* El diseño de arquitectura debe ser realizado en las primeras 8 semanas del proyecto por un equipo de 4 arquitectos de software. Todo el diseño debe ser entregado el 16 de marzo del 2025
* El desarrollo de la primera versión del sistema debe ser realizado en las últimas 8 semanas del proyecto por un equipo de 4 desarrolladores. La implementación debe ser entregada el 25 de mayo del 2025
* El sistema debe cumplir con los requisitos legales y tributarios específicos de cada país donde CCP tiene presencia
* La inversión depende de la entrega del prototipo al finalizar las 16 semanas del proyecto

## Restricciones de tecnología
* El prototipo debe ser desarrollado utilizando la capa gratuita de las herramientas seleccionadas o empleando soluciones open source, con el fin de evitar costos adicionales debido al presupuesto limitado al inicio del proyecto
* La tecnología para implementar el producto, así como para su despliegue es decisión del equipo de trabajo
* El sistema será diseñado siguiendo una arquitectura de microservicios, lo que permitirá una mayor escalabilidad, flexibilidad y facilidad para la gestión de actualizaciones e implementación de nuevas funcionalidades de manera independiente
* La aplicación utilizará PostgreSQL como sistema de gestión de bases de datos, aprovechando sus características de fiabilidad, rendimiento y escalabilidad para manejar grandes volúmenes de datos de manera eficiente​
* El backend de la aplicación será desarrollado en Python 3.13, utilizando el framework Flask 3.1.0​
* El frontend web será desarrollado utilizando ReactJS, un framework moderno y eficiente para la creación de interfaces de usuario interactivas, asegurando una experiencia fluida y rápida​
* El frontend móvil será desarrollado utilizando Android Studio con Kotlin, proporcionando una experiencia nativa de alto rendimiento en dispositivos Android​
* La aplicación será desplegada en Google Cloud Platform (GCP), aprovechando sus servicios escalables y seguros. El proceso de despliegue se automatizará mediante CI/CD, utilizando herramientas como GitHub Actions para integración continua, Docker para contenedores y Kubernetes para orquestación, lo que permitirá entregas rápidas, seguras y sin interrupciones

# Requisitos de calidad
  ## Latencia
  1. El sistema debe permitir la carga masiva de información de productos de un fabricante en menos de 3 segundos.
  2. EL cálculo del tiempo de entrega y la notificación al vendedor deben completarse en menos de 2 segundos.
  3. El registro de un tendero en la aplicación móvil debe completarse en menos de 1 segundo.
  4. La consulta del estado de los pedidos por parte de los tenderos debe respondere en menos de 1 segundo.

  ## Modificabilidad
  1. El sistema debe permitir modificar el algoritmo de optimización de compras en menos de 30 horas / hombre.
  2. El cálculo de rutas de entrega debe poder modificarse en menos de 20 horas / hombre.

  ## Seguridad
  1. El sistema debe detectar y bloquear transacciones sospechosas en menos de 2 segundos.

  ## Escalabilidad
  1. El sistema debe garantizar el algoritmo de recomendación de ubicación de productos en una tienda pueda procesar 20 solicitudes por minuto, con la capacidad de manejar hasta 100 solicitudos por minuto en picos de demanda hasta una hora sin afectar el rendimiento del sistema.
  2. El módulo de ventas debe procesar 100 pedidos por minuto en operación normal.
  3. El módulo de ventas debe soportar hasta 400 pedidos por minuto durante periodos de una hora sin afectar el rendimiento.

  ## Disponibilidad
  1. La aplicación móvil y el módulo de ventas deben estar disponibles 24/7/365
  2. El módulo de fabricantes deben estar disponibles 24/7/365

# Escenarios de calidad
  ## Disponibilidad
  | Fuente | Estímulo | Artefacto| Ambiente | Respuesta | Medida de la respuesta |
|----------|----------|----------|----------|----------|----------|
| Proveedor    | tap en abrir aplicación móvil   | Sistema  | En operación normal | Se carga la información inicial de la aplicación | Se debe poder acceder al sistema 7x24x365 |
| Proveedor        | tap en abrir aplicación móvil   | Sistema    | Operación en sobrecarga  | Se carga la información inicial de la aplicación | Se debe poder acceder al sistema 7x24x365 |

## Escalabilidad
  | Fuente | Estímulo | Artefacto| Ambiente | Respuesta | Medida de la respuesta |
|----------|----------|----------|----------|----------|----------|
| Usuario | click en hacer pedido | Sistema  | En operación normal | Se almacena el pedido en la base de datos y se asigna para el proceso de envío | Se debe poder pasar de 100 pedidos por minuto a 400 pedidos por minuto por hasta 1 hora |
| Usuario | click en hacer pedido | Sistema  | En sobrecarga | Se almacena el pedido en la base de datos y se asigna para el proceso de envío | Se debe poder pasar de 100 pedidos por minuto a 400 pedidos por minuto por hasta 1 hora |

| ID   | EC0 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Vendedor | Consulta la recomendación de ubicación de productos en la tienda del cliente. | Algoritmo de recomendación | Operación normal del sistema. |
| **Respuesta** | **Medida de la Respuesta** |
| Se genera una recomendación de ubicación basada en los productos y características de la tienda. | Procesamiento de **20 solicitudes por minuto**, con una latencia **menor a 2 segundos** por solicitud. |

---

| ID   | EC0 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Vendedor | Consulta la recomendación de ubicación de productos en una tienda durante un evento de alta demanda. | Algoritmo de recomendación | Carga máxima del sistema en picos de demanda. |
| **Respuesta** | **Medida de la Respuesta** |
| Se genera la recomendación de ubicación sin afectar el rendimiento del sistema. | Procesamiento de **hasta 100 solicitudes por minuto** sin degradar la latencia más allá de **3 segundos**. |

---

| ID   | EC0 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Vendedor | Registra un nuevo pedido en la aplicación móvil. | Módulo de cálculo de entrega y notificación. | Operación normal del sistema. |
| **Respuesta** | **Medida de la Respuesta** |
| Se genera el cálculo del tiempo de entrega y se notifica al vendedor. | La operación se completa en **menos de 2 segundos**. |

---

| ID   | EC0 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Vendedor | Registra un nuevo pedido en la aplicación móvil durante un evento de alta demanda (Black Friday, temporada alta). | Módulo de cálculo de entrega y notificación. | Carga máxima del sistema con múltiples solicitudes simultáneas. |
| **Respuesta** | **Medida de la Respuesta** |
| Se genera el cálculo del tiempo de entrega y se notifica al vendedor sin afectar la experiencia de usuario. | La operación se completa en **menos de 2 segundos**, incluso bajo carga alta. |




## Latencia
  | Fuente | Estímulo | Artefacto| Ambiente | Respuesta | Medida de la respuesta |
|----------|----------|----------|----------|----------|----------|
| Tendero | click en consultar estado del pedido | Sistema  | En operación normal | Se muestra toda la información del pedido | En menos de 1 segundo|
| Tendero | click en consultar estado del pedido | Sistema  | En sobrecarga | Se muestra toda la información del pedido | En menos de 1 segundo|