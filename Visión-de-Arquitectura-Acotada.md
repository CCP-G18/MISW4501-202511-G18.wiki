## Modelo de dominio acotado
![imagen](https://github.com/user-attachments/assets/905f1453-2e79-4bad-b239-10fef58ba6b8)

## Modelo de componentes acotado
[![ccp_componentes_acotado](https://github.com/user-attachments/assets/74e87bba-7367-4535-a0df-a5b0ba0cdd00)](https://uniandes-my.sharepoint.com/:u:/g/personal/ja_parrar12_uniandes_edu_co/EWSVg-ZFyytIko6F0ie4bzwBmC3K5UcHqj7osgkSoBHFPw?e=0Ch3yI)

## Modelo de despliegue acotado
[![ccp_deployment_acotado](https://github.com/user-attachments/assets/fdd7936c-756b-4f31-8df2-7f574dd89fdc)](https://uniandes-my.sharepoint.com/:u:/g/personal/ja_parrar12_uniandes_edu_co/ETe-1bd1cP5Ek6FXRX8x1ecBx-xVHbJgVyczmJ14NgPTOg?e=OJkwun)

## Patrones de diseño utilizados

### Arquitectura en capas
Este modelo sigue una arquitectura en capas, donde cada capa tiene una responsabilidad bien definida. Se identifican tres capas principales: la **capa de cliente (Tier Client)**, que contiene las interfaces de usuario; la **capa de gateway (Tier Gateway)**, que actúa como intermediario gestionando autenticación y la comunicación entre capas; y la **capa de negocio (Tier Negocio)**, que maneja la lógica del sistema. Esta estructura permite una separación clara de responsabilidades, facilitando el mantenimiento y evolución del sistema sin afectar otras capas.  

### Patrón de Microservicios  
El diseño del sistema muestra una clara implementación de microservicios, ya que cada funcionalidad importante (como autenticación, gestión de pedidos o consulta de productos) está dividida en componentes independientes dentro de la capa de negocio. Cada uno de estos microservicios puede escalarse y desplegarse de manera separada, mejorando la flexibilidad del sistema y reduciendo la dependencia entre módulos.  

### API Gateway  
La capa de gateway actúa como un **API Gateway**, un patrón que centraliza el acceso a los diferentes microservicios. Este patrón se observa en la gestión de autenticación, consultas y generación de reportes, asegurando que el cliente no interactúe directamente con los servicios internos. Esto proporciona un único punto de entrada para las solicitudes, mejorando la seguridad, administración del tráfico y control de acceso.  

### Patrón de Colas de Mensajes
Relacionado con la arquitectura dirigida por eventos, la presencia de colas de mensajes permite que los procesos no dependan de respuestas inmediatas. En este caso, los módulos de notificación pueden recibir eventos y procesarlos en segundo plano sin bloquear otras operaciones. Este patrón mejora la resiliencia del sistema y distribuye la carga de trabajo de manera más eficiente.  

### Patrón de Validación o Interceptor  
Dentro del módulo de gestión de pedidos, se encuentra un **componente de validación (Validator)**, que sigue el patrón de **validación o interceptor**. Este patrón asegura que los datos cumplan con ciertas reglas antes de ser procesados, lo que mejora la seguridad e integridad de la información gestionada por el sistema.  


