# Objetivos
* Crecimiento del 3% anual por los siguientes 4 años
* Reducir los costos de USD$800.000 en un 10% en los siguientes dos años
* Reducir las pérdidas por perecederos vencidos de USD$450.000 al año en un 60% para el siguiente año

# Restricciones
## Restricciones de negocio
* El sistema debe entrar a operar el 18 de mayo del 2025
* El sistema debe manejar diferentes monedas y cumplir con los requisitos legales y tributarios específicos de cada país donde CCP tiene presencia
* El presupuesto de implementación del sistema es de $0.0 mientras se hace el recaudo de dinero proveniente de la inversión de riesgo
## Restricciones de tecnología
* El desarrollo del sistema debe hacerse con la capa gratuita de cada herramienta; ya que, el presupuesto es limitado hasta recaudar el dinero proveniente de la inversión de riesgo.
* El diseño a implementar debe ser construido por un equipo de 4 personas en 8 semanas
* El desarrollo del sistema debe ser construido por un equipo de 4 personas en 8 semanas

# Requisitos de calidad
* ## Latencia
* * El sistema debe permitir la carga masiva de información de productos de un fabricante en menos de 3 segundos.
* * El sistema debe permitir que el módulo de compras se integre con el módulo de ventas e inventarios, y la información de esos sistemas debe poderse importar en menos de 2 segundos.
* * El sistema debe calcular la optimización de compras en menos de 4 segundos.
* * El sistema debe calcular el tiempo de entrega y notificar en menos de 2 segundos al vendedor la fecha de entrega de los productos.

* ## Modificabilidad
* * El sistema debe permitir modificar el algoritmo de optimización de compras en menos de 30 horas / hombre.
* * El sistema debe permitir modificar o reconfigurar las reglas tributarias y legales de un producto en un país en menos de 10 horas/hombre.
* * El sistema debe permitir crear un nuevo reporte de informes de ventas, por vendedor, por producto y por zonas geográficas, entre otros en menos de 1 hora/hombre.