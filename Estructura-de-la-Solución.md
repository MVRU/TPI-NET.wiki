# 🏛️ Estructura de la Solución: SolutionTpNet

![Arquitectura](https://github.com/user-attachments/assets/4120ed54-c794-47ab-99a6-48a291ae556e)

La arquitectura de la solución está basada en la separación de responsabilidades, siguiendo buenas prácticas de diseño y desarrollo. La solución incluye tanto una aplicación de escritorio (Windows Forms) como una aplicación web (Blazor Server).

A continuación, se describe la estructura y el propósito de cada uno de los proyectos que componen esta solución.

## 📡 Proyecto 1: **API** (ASP.NET Core Web API)
**Propósito**: exponer los servicios de la API que permiten la interacción con los datos del sistema a través de solicitudes HTTP.

- **Tecnologías utilizadas**: ASP.NET Core, API RESTful.
- **Responsabilidad**: 
  - Este proyecto se encarga de proporcionar una **API RESTful** que interactúa con la capa de negocio para realizar operaciones como la creación, actualización, eliminación y consulta de datos relacionados con los estudiantes y sus asistencias.
  - Implementa controladores que definen los **endpoints** para la gestión de las asistencias de los estudiantes.
  - Se comunica con el proyecto **BusinessLogic** para procesar la lógica de negocio y con el proyecto **DataAccess** para acceder a la base de datos.

## 💼 Proyecto 2: **BusinessLogic** (Class Library)
**Propósito**: contiene toda la lógica de negocio necesaria para el funcionamiento del sistema.

- **Tecnologías utilizadas**: .NET Core.
- **Responsabilidad**: 
  - Define las reglas de negocio para gestionar las asistencias, validaciones y operaciones específicas del dominio.
  - El proyecto **BusinessLogic** es **independiente** de las capas de presentación (API, WebApp, DesktopApp) y de la base de datos, lo que permite reutilizar la lógica en diferentes entornos.
  - Este proyecto **no debería** contener lógica relacionada con el acceso a datos ni con la presentación, solo se enfoca en las operaciones de negocio.

## 💾 Proyecto 3: **DataAccess** (Class Library)
**Propósito**: encargado del acceso y manipulación de datos en la base de datos.

- **Tecnologías utilizadas**: Entity Framework Core, ADO.NET.
- **Responsabilidad**: 
  - Contiene las clases que representan las **entidades** del dominio, como `User`, `Attendance`, etc., y los métodos para acceder y manipular estos datos.
  - Define los **repositorios** y las consultas necesarias para interactuar con la base de datos, implementando el patrón **Repository**.
  - Este proyecto interactúa directamente con la base de datos a través de Entity Framework Core y es consumido por el proyecto **BusinessLogic** para obtener y guardar información.

## 🖥️ Proyecto 4: **DesktopApp** (Windows Forms)
**Propósito**: proporcionar la interfaz gráfica de usuario (GUI) para que los usuarios puedan gestionar las asistencias en un entorno de escritorio.

- **Tecnologías utilizadas**: .NET Core, Windows Forms.
- **Responsabilidad**: 
  - Este proyecto es la **interfaz de usuario** de escritorio que permite a los usuarios interactuar con el sistema.
  - Proporciona formularios donde los administradores y profesores pueden registrar, actualizar y visualizar la asistencia de los estudiantes.
  - Se comunica con el proyecto **API** para consumir los servicios RESTful y realizar operaciones como obtener los datos de los estudiantes o registrar una nueva asistencia.

## 📦 Proyecto 5: **SharedModels** (Class Library)
**Propósito**: contener los modelos compartidos entre los diferentes proyectos (API, WebApp, DesktopApp).

- **Tecnologías utilizadas**: .NET Core.
- **Responsabilidad**:
  - Define las **clases DTOs** (Data Transfer Objects) y las entidades comunes que se utilizan en varios proyectos.
  - Estos modelos permiten que tanto la **API**, como el **DesktopApp** y la **WebApp** compartan estructuras de datos comunes, como la representación de un `StudentDTO` o una `AttendanceDTO`.
  - Este proyecto ayuda a evitar la duplicación de código y facilita la comunicación entre las distintas capas de la aplicación.

## 🌐 Proyecto 6: **WebApp** (Blazor Server)
**Propósito**: proporcionar la interfaz de usuario web para gestionar las asistencias y ver la información de los estudiantes.

- **Tecnologías utilizadas**: Blazor Server, .NET Core.
- **Responsabilidad**:
  - Este proyecto es la **interfaz web** de la aplicación, accesible desde un navegador.
  - Utiliza Blazor Server para permitir a los usuarios interactuar con el sistema en tiempo real sin necesidad de recargar la página.
  - Al igual que el **DesktopApp**, se comunica con la **API** para acceder a los servicios RESTful y mostrar los datos relacionados con las asistencias.

***

## 🛠️ Resumen de la Arquitectura

La solución está basada en una arquitectura de **capas**, donde cada capa tiene responsabilidades claras y bien definidas:

1. **API**: exponer servicios RESTful para interactuar con el sistema.
2. **BusinessLogic**: contener la lógica de negocio del sistema.
3. **DataAccess**: gestionar el acceso a la base de datos.
4. **DesktopApp**: interfaz gráfica de escritorio.
5. **SharedModels**: modelos compartidos entre los proyectos.
6. **WebApp**: interfaz gráfica web.

![Screenshot de la estructura del proyecto en Visual Studio](https://github.com/user-attachments/assets/bdf29ace-5fc6-455a-8400-b135c90b1338)

## ✅ Beneficios de la Estructura

- **🔧 Modularidad**: cada proyecto está especializado en una responsabilidad específica, lo que hace que el sistema sea fácil de mantener y extender.
- **📈 Escalabilidad**: al estar separados los diferentes componentes (API, lógica de negocio, acceso a datos, etc.), el sistema puede escalar fácilmente para soportar nuevas características y módulos.
- **♻️ Reusabilidad**: la lógica de negocio y los modelos compartidos pueden ser reutilizados entre los diferentes entornos (web y escritorio).
