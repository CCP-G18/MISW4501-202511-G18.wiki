## **Seguridad**

- ### El sistema debe detectar y bloquear transacciones sospechosas en menos de 2 segundos. 

| ID   | EC03 | Versión | 1 |  
|------|------|---------|---|  
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |  
| Usuario malintencionado | Intento de realizar una transacción con datos inconsistentes | Módulo de seguridad | En operación normal |  
| **Respuesta** | **Medida de la Respuesta** |  
| La transacción es detectada y bloqueada automáticamente. | La detección y bloqueo deben ocurrir en **menos de 2 segundos**. |  

---

| ID   | EC04 | Versión | 1 |  
|------|------|---------|---|  
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |  
| Atacante automatizado | Generación de 1000 intentos de transacción sospechosa por minuto | Módulo de seguridad | Carga máxima del sistema con múltiples solicitudes simultáneas |  
| **Respuesta** | **Medida de la Respuesta** |  
| El sistema identifica y bloquea los intentos de fraude sin afectar el desempeño general. | La detección y bloqueo deben ocurrir en **menos de 2 segundos** por intento. | 

## **Disponibilidad**

- ### La aplicación móvil y el módulo de ventas deben estar disponibles 24/7/365. 

| ID   | EC01 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario | Tap en abrir aplicación móvil | Sistema | En operación normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se carga la información inicial de la aplicación. | Se debe poder acceder al sistema **7x24x365**. |

---

| ID   | EC02 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario | Tap en abrir aplicación móvil | Sistema | Operación en sobrecarga |
| **Respuesta** | **Medida de la Respuesta** |
| Se carga la información inicial de la aplicación. | Se debe poder acceder al sistema **7x24x365**. |

## **Escalabilidad**

- ### El módulo de ventas debe soportar hasta 400 pedidos por minuto durante periodos de una hora sin afectar el rendimiento. 

| ID   | EC03 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario | Click en hacer pedido | Sistema | En operación normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se almacena el pedido en la base de datos y se asigna para el proceso de envío. | Se debe poder pasar de **100 pedidos por minuto a 400 pedidos por minuto** por hasta **1 hora**. |

---

| ID   | EC04 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario | Click en hacer pedido | Sistema | En sobrecarga |
| **Respuesta** | **Medida de la Respuesta** |
| Se almacena el pedido en la base de datos y se asigna para el proceso de envío. | Se debe poder pasar de **100 pedidos por minuto a 400 pedidos por minuto** por hasta **1 hora**. |

- ### El sistema debe garantizar que el algoritmo de recomendación de ubicación de productos en una tienda pueda procesar 20 solicitudes por minuto, con la capacidad de manejar hasta 100 solicitudes por minuto en picos de demanda hasta una hora sin afectar el rendimiento del sistema. 

| ID   | EC05 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Vendedor | Consulta la recomendación de ubicación de productos en la tienda del cliente. | Algoritmo de recomendación | Operación normal del sistema. |
| **Respuesta** | **Medida de la Respuesta** |
| Se genera una recomendación de ubicación basada en los productos y características de la tienda. | Procesamiento de **20 solicitudes por minuto**, con una latencia **menor a 2 segundos** por solicitud. |

---

| ID   | EC06 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Vendedor | Consulta la recomendación de ubicación de productos en una tienda durante un evento de alta demanda. | Algoritmo de recomendación | Carga máxima del sistema en picos de demanda. |
| **Respuesta** | **Medida de la Respuesta** |
| Se genera la recomendación de ubicación sin afectar el rendimiento del sistema. | Procesamiento de **hasta 100 solicitudes por minuto** sin degradar la latencia más allá de **3 segundos**. |

- ### El módulo de ventas debe procesar 100 pedidos por minuto en operación normal.

| ID   | EC04 | Versión | 1 |  
|------|------|---------|---|  
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |  
| Cliente | Generación de pedidos en la plataforma | Módulo de ventas | En operación normal |  
| **Respuesta** | **Medida de la Respuesta** |  
| Los pedidos son procesados correctamente sin retrasos. | El sistema debe procesar **100 pedidos por minuto** en operación normal. | 

---

| ID   | EC05 | Versión | 1 |  
|------|------|---------|---|  
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |  
| Múltiples clientes | Envío simultáneo de 400 pedidos en un minuto | Módulo de ventas | Carga máxima del sistema con múltiples solicitudes simultáneas |  
| **Respuesta** | **Medida de la Respuesta** |  
| El sistema procesa los pedidos sin afectar el rendimiento general. | El sistema debe soportar hasta **400 pedidos por minuto** en períodos de una hora. | 

## **Latencia**

- ### El cálculo del tiempo de entrega y la notificación al vendedor deben completarse en menos de 2 segundos. 

| ID   | EC07 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Vendedor | Registra un nuevo pedido en la aplicación móvil. | Módulo de cálculo de entrega y notificación. | Operación normal del sistema. |
| **Respuesta** | **Medida de la Respuesta** |
| Se genera el cálculo del tiempo de entrega y se notifica al vendedor. | La operación se completa en **menos de 2 segundos**. |

---

| ID   | EC08 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Vendedor | Registra un nuevo pedido en la aplicación móvil durante un evento de alta demanda (Black Friday, temporada alta). | Módulo de cálculo de entrega y notificación. | Carga máxima del sistema con múltiples solicitudes simultáneas. |
| **Respuesta** | **Medida de la Respuesta** |
| Se genera el cálculo del tiempo de entrega y se notifica al vendedor sin afectar la experiencia de usuario. | La operación se completa en **menos de 2 segundos**, incluso bajo carga alta. |

- ### La consulta del estado de los pedidos por parte de los tenderos debe responder en menos de 1 segundo. 

| ID   | EC09 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Tendero | Click en consultar estado del pedido | Sistema | En operación normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se muestra toda la información del pedido. | La operación se completa en **menos de 1 segundo**. |

---

| ID   | EC10 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Tendero | Click en consultar estado del pedido | Sistema | En sobrecarga |
| **Respuesta** | **Medida de la Respuesta** |
| Se muestra toda la información del pedido. | La operación se completa en **menos de 1 segundo**. |

- ### El registro de un tendero en la aplicación móvil debe completarse en menos de 1 segundo. 

| ID   | EC07 | Versión | 1 |  
|------|------|---------|---|  
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |  
| Cliente | Ingreso de datos y solicitud de registro | Aplicación móvil | En operación normal |  
| **Respuesta** | **Medida de la Respuesta** |  
| El cliente es registrado exitosamente en el sistema. | El registro debe completarse en **menos de 1 segundo**. |  

---

| ID   | EC10 | Versión | 1 |  
|------|------|---------|---|  
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |  
| Cliente | Intento de registro durante una caída del servidor | Aplicación móvil | Ambiente fallido (servidor no disponible) |  
| **Respuesta** | **Medida de la Respuesta** |  
| Se muestra un mensaje de error y se permite reintentar el registro automáticamente cuando el sistema vuelva a estar disponible. | El sistema debe notificar el fallo en **menos de 1 segundo** y gestionar el reintento una vez restaurado el servicio. |

---

## Modificabilidad 

- ### El cálculo de rutas de entrega debe poder modificarse en menos de 20 horas/hombre. 

| ID   | EC11 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Desarrollador | Se solicita una modificación en el algoritmo de cálculo de rutas para mejorar la eficiencia en la distribución. | Algoritmo de cálculo de rutas | Condiciones normales de trabajo y desarrollo. |
| **Respuesta** | **Medida de la Respuesta** |
| Se implementa y despliega la modificación solicitada en el algoritmo de cálculo de rutas. | La modificación debe completarse en **menos de 20 horas/hombre**. |

---

| ID   | EC12 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Desarrollador | Se solicita un ajuste en el algoritmo de cálculo de rutas debido a cambios en la normativa de transporte. | Algoritmo de cálculo de rutas | Condiciones urgentes con alta prioridad en el cambio. |
| **Respuesta** | **Medida de la Respuesta** |
| Se actualiza el algoritmo de cálculo de rutas con los cambios normativos y se valida su funcionamiento. | La modificación debe completarse en **menos de 20 horas/hombre**. |

---
## Requisito: El módulo de fabricantes deben estar disponibles 24/7/365
Atributo de calidad: **Disponibilidad**

| ID   | EC13 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Director de compras | Hacer clic en "Registrar fabricante" | Sistema | En operación normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se registra correctamente el fabricante con toda la información proporcionada | El sistema debe estar disponible **7x24x365** garantizando el proceso de registro. |

---

| ID   | EC14 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Director de compras | Hacer clic en "Registrar fabricante" | Sistema | Carga máxima del sistema en picos de alta demanda |
| **Respuesta** | **Medida de la Respuesta** |
| Se registra correctamente el fabricante con toda la información proporcionada | El sistema debe estar disponible **7x24x365** garantizando el proceso de registro. |

---

## Requisito: El sistema debe permitir la carga masiva de información de productos de un fabricante en menos de 3 segundos.
Atributo de calidad: **Latencia**

| ID   | EC15 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Director de compras | Hacer clic en "Registrar productos" después de cargar el archivo con datos de los producto | Sistema | En operación normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se registran correctamente todos los productos de manera masiva  | El registro masivo de los productos debe completarse en menos de 3 segundos. |

---

| ID   | EC16 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Director de compras | Hacer clic en "Registrar productos" después de cargar el archivo con datos de los producto | Sistema | Carga máxima del sistema en picos de alta demanda |
| **Respuesta** | **Medida de la Respuesta** |
| Se registran correctamente todos los productos de manera masiva  | El registro masivo de los productos debe completarse en menos de 3 segundos. |

---

## Requisito: El sistema debe permitir modificar el algoritmo de optimización de compras en menos de 30 horas / hombre.
Atributo de calidad: **Modificabilidad**

| ID   | EC17 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Desarrollador | Modifica el algoritmo de optimización de compras | Sistema | En operación normal |
| **Respuesta** | **Medida de la Respuesta** |
| La modificación se realiza exitosamente en el sistema, sin errores ni fallos durante el proceso. | La modificación debe completarse en menos de 30 horas/hombre. |

---

| ID   | EC18 | Versión | 1 |
|------|------|---------|---|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Desarrollador | Modifica el algoritmo de optimización de compras | Sistema | Carga máxima del sistema en picos de alta demanda |
| **Respuesta** | **Medida de la Respuesta** |
| La modificación se realiza exitosamente en el sistema, sin errores ni fallos durante el proceso. | La modificación debe completarse en menos de 30 horas/hombre. |

---