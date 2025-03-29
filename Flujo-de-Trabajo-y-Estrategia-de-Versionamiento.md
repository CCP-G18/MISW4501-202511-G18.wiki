El flujo de trabajo se basará en el GitHub Flow, que es una práctica de desarrollo que fomenta la colaboración y la integración continua a través de branches, pull requests (PRs) y revisiones de código. El flujo de trabajo se aplicará en los tres repositorios que componen el proyecto:
 * [Backend](https://github.com/CCP-G18/MISW4502-ProyectoFinal2-Backend-Web)
 * [Frontend](https://github.com/CCP-G18/MISW4502-Proyecto-Final2-Frontend-Web)
 * [Mobile](https://github.com/CCP-G18/MISW4502-ProyectoFinal2-Android-Mobile)

## 1. Flujo de Trabajo: GitHub Flow

El flujo de trabajo que se llevará a cabo en el proyecto se basa en el modelo **GitHub Flow**, que es simple, eficaz y enfocado en la integración continua. El flujo de trabajo se divide en los siguientes pasos:

### 1.1 Crear una rama para cada tarea
Cuando un miembro del equipo comienza a trabajar en una nueva tarea o funcionalidad, debe crear una nueva rama basada en **main**. El nombre de la rama debe describir claramente la tarea a realizar. Ejemplos de nombres de ramas:

- `feature/nueva-funcionalidad`
- `bugfix/correccion-error`
- `hotfix/urgente-reparacion`

La rama debe contener los cambios relacionados solo con la tarea específica.

![image](https://github.com/user-attachments/assets/e92c0a7e-1a9e-4b7f-92ae-f1a134c05370)

### 1.2 Realizar los cambios y commits
El desarrollador realiza los cambios necesarios en la rama recién creada. Se deben hacer **commits pequeños y frecuentes**, describiendo claramente los cambios realizados en cada uno.

### 1.3 Abrir un Pull Request (PR)
Una vez que los cambios estén listos, el desarrollador debe abrir un **Pull Request (PR)** desde su rama hacia la rama **main** del repositorio correspondiente (Backend, Frontend o Mobile). 

El PR debe contener:
- Un título descriptivo.
- Una descripción detallada del trabajo realizado.
- Referencia a tickets o issues relacionados si es necesario.

### 1.4 Revisión de código
El equipo revisará el código y el PR. Durante la revisión, se verificarán aspectos como:
- Calidad del código.
- Posibles conflictos con otras ramas.
- La funcionalidad del código.

El PR debe ser aprobado antes de fusionarlo.

### 1.5 Fusionar el PR
Una vez aprobado el PR, el desarrollador responsable del cambio fusionará la rama en **main** (Squash and Merge).

### 1.6 Desplegar
Después de fusionar el PR, se debe ejecutar el proceso de despliegue de acuerdo con el flujo de **CI/CD** configurado.

### 1.7 Eliminar la rama
Una vez fusionado el PR, la rama debe ser eliminada, tanto localmente como remotamente, para mantener el repositorio limpio.

## 2. Estrategia de Versionamiento

El proyecto seguirá el **Versionado Semántico (SemVer)** para gestionar las versiones del software.

### 2.1 Convención de Versionado Semántico (SemVer)
El versionado será estructurado de la siguiente manera:

- **MAJOR**: Incrementado cuando se introducen cambios incompatibles con versiones anteriores.
- **MINOR**: Incrementado cuando se agregan nuevas funcionalidades de manera compatible con versiones anteriores.
- **PATCH**: Incrementado cuando se corrigen errores sin agregar nuevas funcionalidades.

![image](https://github.com/user-attachments/assets/f38e3b14-6737-4988-9d1a-a84a171cba65)

### 2.2 Uso de Etiquetas (Tags)
Las versiones estables serán marcadas con **etiquetas de Git** en la rama **main**. Cada nueva versión de producción recibirá una etiqueta que refleje el número de versión correspondiente. Las etiquetas deben seguir la convención de **SemVer**.

Ejemplos de etiquetas:
- `v1.0.0` – Primera versión estable.
- `v1.1.0` – Nueva funcionalidad compatible con `v1.0.0`.
- `v1.0.1` – Corrección de errores para `v1.0.0`.

### 2.3 Ramas para Manejo de Versiones
Las ramas de trabajo deben crearse desde la rama **main** para garantizar que todo el código que se integre sea parte de la próxima versión.

Las ramas principales son:
- **main**: Contiene el código estable y listo para producción. Toda la integración de nuevas funcionalidades y correcciones se realiza directamente en esta rama.
- `feature/{nombre}`: Ramas específicas para nuevas funcionalidades.
- `bugfix/{nombre}`: Ramas para la corrección de errores.
- `hotfix/{nombre}`: Ramas para correcciones urgentes que se deben integrar rápidamente.

### 2.4 Creación de Releases
Cada vez que se esté listo para lanzar una nueva versión, se creará un **release** en GitHub.

### 2.5 Despliegue y CI/CD
Al fusionar un PR en **main**, el proceso de **CI/CD** se activa automáticamente para ejecutar pruebas y desplegar el código a los entornos correspondientes. Esto asegura que los cambios estén validados y desplegados de manera consistente.
