# MOCKER WEB

MOCKER WEB es una plataforma diseñada para que desarrolladores, ingenieros y equipos de investigación puedan configurar, gestionar y monitorear simulaciones de sensores a través de una interfaz intuitiva. La herramienta optimiza la validación y prueba en proyectos IoT, facilitando la innovación y maximizando la eficiencia en el desarrollo.


## Descripción General

MOCKER WEB ofrece tres vistas especializadas que simplifican cada etapa del proceso, reduciendo tiempos y recursos para lograr implementaciones confiables y efectivas:

- **Configuración:** Permite cargar esquemas de simulación en formato YAML y, opcionalmente, aplicar un template en texto plano para definir la presentación de los logs.
- **Gestión:** Facilita la manipulación de simulaciones, ofreciendo funcionalidades para iniciar, detener o eliminar procesos, y consultar su estado (en ejecución o suspendido).
- **Monitoreo:** Brinda acceso en tiempo real a logs detallados, permitiendo analizar el comportamiento de la simulación e identificar oportunidades de mejora.


## Propósito y Objetivos

### Objetivo General

Optimizar el flujo de trabajo en el desarrollo y prueba de proyectos IoT mediante una solución integral y estandarizada para la simulación de sensores.

### Objetivos Específicos

- **Configuración:**  
  Permitir la carga de esquemas en formato YAML y la aplicación opcional de un template para definir la presentación de la información en los logs.

- **Gestión:**  
  Ofrecer funcionalidades para iniciar, detener o eliminar simulaciones, y consultar su estado.

- **Monitoreo:**  
  Proporcionar acceso en tiempo real a logs detallados, facilitando el análisis del comportamiento y la identificación de mejoras.


## Público Objetivo

MOCKER WEB está dirigido a:

- **Desarrolladores IoT:** Profesionales y estudiantes que necesitan simular sensores y escenarios operativos sin depender de prototipos físicos.
- **Equipos de Innovación y Desarrollo:** Organizaciones y laboratorios que requieren un entorno estandarizado para acelerar y optimizar procesos de prueba.
- **Investigadores y Académicos:** Usuarios que buscan herramientas para experimentar, validar nuevas soluciones y evaluar el rendimiento de aplicaciones IoT.


## Tecnologías y Herramientas Utilizadas

### Frameworks y Lenguajes

- **Angular:** Framework principal para el desarrollo de la aplicación web.
- **TypeScript:** Lenguaje que aporta tipado estático y robustez al código.
- **SCSS:** Preprocesador CSS que facilita la organización de estilos.
- **Tailwind CSS:** Framework utilitario para crear diseños modernos y responsivos.
- **Angular CLI:** Herramienta de línea de comandos para generar componentes y administrar el proyecto.
- **npm:** Administrador de paquetes para la gestión de dependencias.
- **Git:** Sistema de control de versiones.
- **Visual Studio Code:** Editor de código recomendado para Angular y TypeScript.
- **RxJS:** Biblioteca para programación reactiva en Angular.

### Dependencias Principales

| **Dependencia** | **Descripción** |
| --------------- | --------------- |
| **@angular/common, @angular/compiler, @angular/core, @angular/forms, @angular/platform-browser, @angular/platform-browser-dynamic, @angular/router** | Componentes básicos del framework Angular. |
| **@angular/cdk** | Conjunto de herramientas para facilitar el desarrollo de componentes. |
| **@angular/material** | Biblioteca de componentes UI basados en Material Design. |
| **rxjs** | Manejo de flujos de datos reactivos. |
| **tslib** | Funciones auxiliares para el código TypeScript. |
| **yaml** | Manejo y parseo de archivos YAML. |
| **zone.js** | Implementa zonas para la detección de cambios en Angular. |

### Dependencias de Desarrollo

| **Dependencia** | **Descripción** |
| --------------- | --------------- |
| **@angular-devkit/build-angular** | Herramienta para construir y empaquetar la aplicación. |
| **@angular/cli** | Interfaz de línea de comandos para el desarrollo con Angular. |
| **@angular/compiler-cli** | Permite la compilación AOT (Ahead-of-Time) en Angular. |
| **typescript** | Añade tipado estático a JavaScript. |
| **@types/jasmine & jasmine-core** | Herramientas y definiciones para pruebas unitarias con Jasmine. |
| **Karma y sus plugins** (karma-chrome-launcher, karma-coverage, karma-jasmine, karma-jasmine-html-reporter) | Framework y utilidades para ejecutar y reportar pruebas. |
| **tailwindcss, autoprefixer, postcss** | Herramientas para el manejo de estilos y diseño responsivo. |
| **@types/yaml** | Definiciones de tipos para trabajar con la librería YAML. |

---

## Estructura del Proyecto

La organización del proyecto sigue una estructura clara que facilita la localización de archivos y la gestión del código.

### Estructura General

| **Elemento** | **Descripción** |
| ------------ | --------------- |
| ![Estructura General](https://drive.google.com/uc?export=view&id=1pKTCI6PlQnquStdfkuDNiXNu2GqnIzQ0) | **.angular/**: Configuración interna de Angular.<br>**.vscode/**: Configuraciones para Visual Studio Code.<br>**dist/**: Archivos compilados listos para producción.<br>**node_modules/**: Dependencias del proyecto.<br>**public/**: Archivos estáticos (usualmente se ubica `assets/` en `src/`).<br>**Dockerfile / docker-compose.yml**: Archivos para contenedorización.<br>**nginx.conf**: Configuración de NGINX para producción.<br>**package.json / package-lock.json**: Dependencias y scripts.<br>**README.md**: Documentación principal.<br>**tailwind.config.js**: Configuración de Tailwind CSS.<br>**tsconfig.*.json**: Opciones de compilación de TypeScript. |

### Contenido de la Carpeta `src`

| **Elemento** | **Descripción** |
| ------------ | --------------- |
| <div align="center"><img src="https://drive.google.com/uc?export=view&id=1z8n2bN889KPmCQ_k5fkP_fMcrPdTS09l" alt="Contenido de la Carpeta src" style="max-width: 100%; display: block; margin: 0 auto;"></div> | **app/**: Componentes, vistas, servicios y demás archivos Angular.<br>**environments/**: Configuraciones para distintos entornos (desarrollo, producción, etc.).<br>**index.html**: Archivo HTML raíz.<br>**main.ts**: Punto de entrada de la aplicación.<br>**styles.scss**: Hoja de estilos global. |

### Contenido de la Carpeta `app`

| **Elemento** | **Descripción** |
| ------------ | --------------- |
| ![Carpeta app](https://drive.google.com/uc?export=view&id=1fcEw8chmkUJWa3pzi3cukTUb3VynAQwO) | **log/**: Vistas y servicios para registros (logs).<br>**scheme/**: Módulos y componentes para manejar esquemas de simulación (archivos YAML).<br>**simulation/**: Página Home y componentes para iniciar, detener y gestionar simulaciones.<br>**shared/**: Componentes y servicios reutilizables (cabeceras, notificaciones, etc.).<br>**utilities/**: Variables SCSS, funciones auxiliares y otros recursos generales.<br>**app.component.html / .scss / .ts**: Componente raíz encargado del bootstrap y la estructura básica.<br>**app.config.ts**: Configuración personalizada con constantes y valores globales.<br>**app.routes.ts**: Define las rutas principales asociando paths a componentes o módulos. |


## Guía de Uso

Esta sección detalla las instrucciones básicas para utilizar MOCKER WEB.

### Vista de Esquemas

1. **Acceder a la Vista de Esquemas**  
   Dirígete a la sección **Esquemas**. Si no se ha cargado ningún esquema, la tabla mostrará el mensaje _“No hay esquemas...”_.

   <div align="center">
     <img src="https://drive.google.com/uc?export=view&id=19Rib7WSOoVBenNqUjIvvcT9n_UO9brI4" alt="Vista Esquemas (main)" style="max-width: 100%; display: block; margin: 1rem auto;">
   </div>

2. **Subir un Esquema**  
   Sigue estos pasos:
   1. Presiona el botón **Subir esquema**.
   2. Selecciona el archivo `.yaml` que define la simulación.
   3. Haz clic en **Abrir** para cargar el archivo.

   <div align="center">
     <img src="https://drive.google.com/uc?export=view&id=1E4miklD9tOcwWhv31S9ar3Y5lwok06rW" alt="Subir Esquema" style="max-width: 100%; display: block; margin: 1rem auto;">
   </div>

3. **Visualizar el Nuevo Esquema**  
   Una vez confirmada la carga, la aplicación notificará que el esquema se ha cargado correctamente y se mostrará en la tabla junto con su ID y Nombre.

   <div align="center">
     <img src="https://drive.google.com/uc?export=view&id=1s-N-AEc3HSkrwoTOSjjob4AiQazbtXxU" alt="Carga del Esquema" style="max-width: 100%; display: block; margin: 1rem auto;">
   </div>

4. **Acciones Disponibles**  

   <div align="center">

   | **Acción**             | **Descripción**                                                                                          | **Imagen**                                                                                                                                              |
   | ---------------------- | -------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | **Subir Template**     | Permite subir un archivo **.txt** que define cómo se presentarán los logs de la simulación.                | ![Botón Template](https://drive.google.com/uc?export=view&id=1sDy0tXVMMskgNFR9Rq0XHV1IcbJDXtEI)                                                        |
   | **Iniciar Simulación** | Inicia la simulación. Una vez activada, este botón se reemplaza por **Pausar**.                           | ![Botón Play](https://drive.google.com/uc?export=view&id=103Rz_slkfCWtW8jwBMFRhsch2PzZSky4)                                                           |
   | **Eliminar Esquema**   | Elimina el esquema de la lista.                                                                          | ![Botón Eliminar](https://drive.google.com/uc?export=view&id=1huo6nD3r9hUt2ITen_zKlfb9yrfmc-pL)                                                        |

   </div>

   Tras iniciar la simulación, podrás navegar a las vistas de **Simulaciones** (Gestión y Monitoreo) para supervisar el proceso.


### Vista de Simulaciones

En esta vista se listan todas las simulaciones derivadas de los esquemas cargados. Cada simulación muestra:

- **ID y Nombre:**  
  Datos de identificación que facilitan la correlación con el esquema original.
- **Estado:**  
  Indicador del estado actual de la simulación: "En Ejecución" o "Suspendido".


<!-- Imagen adicional debajo de la Vista de Simulaciones -->
<div align="center" style="margin-top: 1rem;">
  <img src="https://drive.google.com/uc?export=view&id=1E5gM6Qr9F6bm61Zharcbay1lMPXXN_98" alt="Vista de Simulaciones - Adicional" style="max-width: 100%; display: block; margin: 1rem auto;">
</div>


#### Acciones Disponibles

<div align="center">

| **Acción**                | **Descripción**                                                                                              | **Imagen**                                                                                                                                                    |
| ------------------------- | ------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Iniciar Simulación**    | Botón para comenzar la simulación (al iniciar, se muestra el botón **Pausar** en la misma ubicación).          | ![Botón Play](https://drive.google.com/uc?export=view&id=103Rz_slkfCWtW8jwBMFRhsch2PzZSky4)                                                                     |
| **Pausar Simulación**     | Permite suspender temporalmente la simulación.                                                               | ![Botón Pausa](https://drive.google.com/uc?export=view&id=1Afm4mckRS16deLI4qa0Gd6vg6oGL0-O_)                                                                    |
| **Eliminar Simulación**   | Opción para eliminar la simulación de la lista.                                                              | ![Botón Eliminar](https://drive.google.com/uc?export=view&id=1huo6nD3r9hUt2ITen_zKlfb9yrfmc-pL)                                                                    |

</div>

Además, al hacer clic en el ID, nombre o estado (cualquier parte de la fila excepto las acciones) se accederá a la vista de logs detallados de la simulación.

---

### Vista de Logs

La vista de Logs proporciona acceso en tiempo real a los registros de la simulación para un análisis detallado del comportamiento del sistema. Desde esta vista también es posible pausar, iniciar o eliminar la simulación.

<div align="center">
  <img src="https://drive.google.com/uc?export=view&id=1cuSyTF8AamJfYV5OoiRRR77z5_a8CVMd" alt="Logs" style="max-width: 100%; display: block; margin: 1rem auto;">
</div>
