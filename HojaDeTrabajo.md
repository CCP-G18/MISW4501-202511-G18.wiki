# Objetivos
* Crecimiento del 3% anual por los siguientes 4 años
* Reducir los costos de USD$800.000 en un 10% en los siguientes dos años
* Reducir las pérdidas por perecederos vencidos de USD$450.000 al año en un 60% para el siguiente año
* Reducir costos operativos en un 10% en dos años.
* Reducir en un 60% las pérdidas por productos perecederos en un año.
* Incrementar la participación de CCP en el mercado en un 3% anual durante los proximos 4 meses.
* Reducir en un 25% el tiempo de gestión de inventarios en bodegas en un año.
* Reducir en un 40% los tiempos de espera para la confirmación de pedidos en un año.

# Restricciones
## Restricciones de negocio
* El sistema debe entrar a operar el 18 de mayo del 2025.
* El sistema debe manejar diferentes monedas y cumplir con los requisitos legales y tributarios específicos de cada país donde CCP tiene presencia.
* El presupuesto de implementación del sistema es de $0.0 mientras se hace el recaudo de dinero proveniente de la inversión de riesgo.

## Restricciones de tecnología
* El desarrollo del sistema debe hacerse con la capa gratuita de cada herramienta; ya que, el presupuesto es limitado hasta recaudar el dinero proveniente de la inversión de riesgo.
* El diseño a implementar debe ser construido por un equipo de 4 personas en 8 semanas
* El desarrollo del sistema debe ser construido por un equipo de 4 personas en 8 semanas

# Requisitos de calidad
  ## Latencia
  > 1. El sistema debe permitir la carga masiva de información de productos de un fabricante en menos de 3 segundos.
  > 2. EL cálculo del tiempo de entrega y la notificación al vendedor deben completarse en menos de 2 segundos.
  > 3. El registro de un tendero en la aplicación móvil debe completarse en menos de 1 segundo.
  > 4. La consulta del estado de los pedidos por parte de los tenderos debe respondere en menos de 1 segundo.

  ## Modificabilidad
  > 1. El sistema debe permitir modificar el algoritmo de optimización de compras en menos de 30 horas / hombre.
  > 2. El cálculo de rutas de entrega debe poder modificarse en menos de 20 horas / hombre.

  ## Seguridad
  > 1. El sistema debe detectar y bloquear transacciones sospechosas en menos de 2 segundos.
  > 2. El acceso a los módulos críticos de ventas e inventarios debe ser controlado por roles y autenticación con JWT.
  > 3. Toda información financiera y transaccional debe ser cifrada con AES-256.

  ## Escalabilidad
  > 1. El sistema debe garantizar el algoritmo de recomendación de ubicación de productos en una tienda pueda procesar 20 solicitudes por minuto, con la capacidad de manejar hasta 100 solicitudos por minuto en picos de demanda hasta una hora sin afectar el rendimiento del sistema.
  > 2. El módulo de ventas debe procesar 100 pedidos por minuto en operación normal.
  > 3. El módulo de ventas debe soportar hasta 400 pedidos por minuto durante periodos de una hora sin afectar el rendimiento.

  ## Disponibilidad
  > 1. La aplicación móvil y el módulo de ventas deben estar disponibles 24/7/365
