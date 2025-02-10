# Tecnologías y Frameworks para el desarrollo de la Aplicación Web y Móvil de CCP

## 1. Contexto del Proyecto

CCP es una empresa dedicada a la distribución y venta de productos de consumo masivo en 5países. Su objetivo es optimizar los procesos de compra, venta y logística mediante la implementación de una nueva plataforma digital, que incluirá tanto una aplicación web como una aplicación móvil para la fuerza de ventas y los tenderos.

**Principales Funcionalidades WEB:**

- Registro de fabricantes y carga de productos (individual y masiva)
- Registro de vendedores y creación de planes de venta
- Consulta de reportes de vendedores
- Localización de productos en bodegas
- Generación de rutas de entrega

**Principales Funcionalidades MÓVIL – Fuerza de ventas:**

- Consulta de clientes y ruta de visita
- Registro de visita y creación de pedidos en línea
- Procesamiento de video para recomendaciones de productos

**Principales Funcionalidades MÓVIL – Clientes:**

- Registro y creación de pedidos
- Consulta de estados de pedidos y entregas programadas


## 2. Arquitectura General

La solución incluirá una **aplicación web** para la gestión administrativa (compras, ventas, logística) y una **aplicación móvil** para la fuerza de ventas y los clientes (tenderos). Los sistemas deberán ser capaces de integrarse con otras plataformas internas y manejar grandes volúmenes de datos y transacciones.

## 3. Tecnologías para la Aplicación Web

### 3.1 Backend

- Python
  - Framework: **FastAPI**
  - Framework para pruebas unitarias: **pytest**

### 3.2 Frontend

- Angular
  - Framework para pruebas unitarias: **Jasmine**

### 3.3 Base de Datos

- PostgreSQL

## 4. Tecnologías para la Aplicación Móvil

### 4.1 Desarrollo

  - Kotlin (Android)(Jetpack Compose)
    - Framework para pruebas unitarias: **JUnit**

## 5. Tecnologías de Infraestructura

### 5.1 Servicios Cloud

  - Google Cloud Platform
  
### 5.2 Contenedores y Orquestación

  - Docker
  - Kubernetes

### 5.3 DevOps y CI/CD

  - GitHub Actions
  - Google Cloud Platform

### 5.4 Infraestructura como código

  - Terraform

## 6. Tecnologías para Pruebas

### 6.1 Pruebas de Carga y Estrés

  - Apache JMeter
  - Postman

### 6.2 Pruebas de Seguridad

  - Locust

### 6.3 Pruebas de Accesibilidad

  - Google Lighthouse
  - Framework Pruebas de Accesibilidad (Integrado en Android Studio)

### 6.4 Pruebas de Internacionalización y Localización

  - i18n
  - Puppeteer

### 6.5 Pruebas Exploratorias

  - Firebase

### 6.6 Pruebas E2E

  - Cypress
  - Espresso
  - UI Automator

## 7. Tecnologías para validación de código estático

  - SonarQube
  - Detekt

## 8. Ambientes de desarrollo

  - Ambiente local
  - Ambiente de desarrollo
  - Ambiente de producción