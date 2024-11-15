# ![image](https://github.com/user-attachments/assets/39abf2f8-3e98-4ea4-a545-384bb21f0208) **Seguimiento de Asistencia Académica**

- **Asignatura:** [Tecnologías de Desarrollo de Software IDE](https://github.com/NetUTNRosario/Labs)
- **Comisión:** 3EK01  
- **Estado:** `Pendiente`


## 👥 **Grupo N°3 - Integrantes**
- **`50671`** - Gustavo Giampietro
- **`47889`** - Santiago Liveratore
- **`48042`** - Marina Milo

---

## **1. Descripción del Proyecto**

### 1.1 **Objetivo**
El objetivo del proyecto es desarrollar un sistema de seguimiento de asistencias en Visual Studio con tecnologías .NET, permitiendo a los usuarios con rol de `Professor` administrar y monitorear la asistencia de los `Student`, evaluar el rendimiento académico y gestionar otros aspectos clave de la vida universitaria. Este sistema facilitará la verificación del cumplimiento de las condiciones de regularidad y promoción de cada `Subject`.

### 1.2 **Alcance**
El sistema incluye:
- **Autenticación y autorización de usuarios.**
- **Gestión de roles y permisos** (estudiantes, profesores, administradores).
- **Administración de asignaturas y cursos.**
- **Gestión de asistencias.**
- **Generación de reportes visuales**.

### 1.3 **Tecnologías Utilizadas**
- **.NET Core:** plataforma de desarrollo para crear aplicaciones modernas y escalables.
- **C#:** lenguaje de programación utilizado para el desarrollo de la lógica de negocio.
- **Entity Framework Core:** ORM para interactuar con la base de datos de forma eficiente.
  - **ADO .NET:** utilizado para consultas menores a la base de datos.
- **SQL Server:** sistema de gestión de bases de datos para almacenar la información.
- **Visual Studio:** IDE utilizado para desarrollar, depurar y ejecutar la aplicación.

---

## 2. **Descripción del Sistema**

### 2.1 **Dominio del Sistema**

```mermaid
classDiagram
    DbContext <|-- UniversityContext
    UniversityContext : +DbSet~Course~ courses
    UniversityContext : +DbSet~Schedule~ schedules
    UniversityContext : +DbSet~Subject~ subjects
    UniversityContext : +DbSet~Enrollment~ enrollments
    UniversityContext : +DbSet~Student~ students
    UniversityContext : +DbSet~Professor~ professors
    UniversityContext : +DbSet~Attendance~ attendances
```

```mermaid
classDiagram
    User <|-- Student
    User <|-- Professor
    User <|-- Admin
    Professor "*" -- "*" Course
    Enrollment "1" -- "*" Attendance
    Student "1" -- "*" Enrollment
    Enrollment "*" -- "1" Course
    Course "*" -- "*" Schedule
    Course "*" -- "1" Subject

    class User{
      +File: String
      +Role: ~enum‎~UserRole
      +Name: String
      +LastName: String
      +Email: String
      +Address: String
      +Password: String
    }
    class Subject{
      +Id: Integer
      +Description: String
      +RequiredAttendancePercentage: Real
      +getCourses(): List~Course~
    }
    class Attendance{
      +Id: Integer
      +Timestamp: DateTime
    }
    class Student{
        +enroll(CourseId: Integer): Void
        +getCourses(): List~Course~
    }
    class Professor{
        +Specialization: ~Enum~ProfessorSpecialization
        +markAttendance(s: Student, c: Course, d: Date): Void
    }
    class Admin{
        +Position: String
    }
    class Enrollment{
        +Id: Integer
        +EnrollmentDate: DateTime
        +FinalGrade: Real
        +getEnrollmentStatus(): ~enum‎~EnrollmentStatus
    }
    class Course{
        +Id: Integer
        +Section: String
        +Year: Integer
        +StartDate: DateTime
        +EndDate: DateTime
        +Quota: Integer
        +getStudents(): List~Student~
        +hasAvailableQuota(): Boolean
        +getTotalClasses(): Integer
    }
    class Schedule{
        +Id: Integer
        +Day: ~Enum~DayOfWeek
        +StartTime: Time
        +EndTime: Time
    }

note for Admin "El cargo (position) puede ser bedel, administrativo
con todos los privilegios o alguna otra descripción relevante"
note for Schedule "DayOfWeek: Lunes, Martes, ..., Domingo"
note for User "UserRole: Student, Professor, Admin"
note for Enrollment "EnrollmentStatus: Pendiente, Regular, Aprobado, Libre"
note for Professor "ProfessorSpecialization: Teoría, Práctica, Auxiliar, Otro"
```

- **Consideraciones del Modelo:**
  1. Se omiten métodos como `create`, `update`, `delete`, `login` y `signin` por considerarse implícitos.
  2. Se omiten tablas intermedias como `CourseSchedule` y `CourseUser`.
  3. Un horario `Schedule` puede asignarse a varios cursos `Courses`, lo que reduce redundancia y facilita la reutilización de horarios comunes al crear cursos.
  4. Algunos atributos y clases fueron reemplazados por Enumerables `Enum` para que estén limitados a ciertos valores predefinidos.

- **Cuestiones a Resolver:**
  1. ¿Mantener las condiciones de regularidad y promoción en `Subject` o crear una clase específica?
      - ¿Se incluirán condiciones adicionales como calificaciones y promedios?

### 2.2 Permisos de Usuarios
#### Admin
**Los administradores tienen los siguientes permisos:**
- **Gestionar Cursos:** acceso total para crear, modificar y eliminar cursos.
- **Marcar Asistencia:** capacidad para registrar la asistencia de alumnos.
- **Consultar Información de Usuarios:** visualización de información básica de alumnos, profesores y otros administradores.
- **Generar Reportes:** acceso a reportes, como asistencias por curso.

#### Profesores
**Los profesores tienen los siguientes permisos:**
- **Marcar Asistencia:** registrar la asistencia de alumnos **solo** en los cursos que imparten.
- **Consultar Información de Alumnos:** visualizar información básica de alumnos inscritos en sus cursos.
- **Ver Información del Curso:** acceder a detalles de horarios y condiciones de regularidad de cursos que imparten.
- **Consultar Reportes:** generar reportes de asistencia y rendimiento de alumnos en sus cursos.

### 2.3 Reglas de Negocio
#### 2.3.1 Determinación del Estado de un Alumno en un Curso
El `Status` del alumno con un curso (`Enrollment`) se calcula automáticamente según la asistencia:
- **Pendiente:** curso en progreso o sin comenzar, sin exceder el límite de inasistencias.
- **Regular:** cumple con la asistencia mínima y otros requisitos del curso.
- **Libre:** excede el límite de inasistencias o abandona el curso.
    - Este estado es utilizado también como "baja lógica" si se elimina el `Enrollment`.

#### 2.3.2 Validación de Asistencia
La asistencia debe coincidir con los horarios del curso. La asistencia fuera de los horarios establecidos no es válida.

#### 2.3.3 Múltiples Horarios de Curso
Cada curso puede tener varios horarios en diferentes días, los cuales deben gestionarse para reflejar el cronograma de clases.
- Esto considerando que un curso puede ser impartido por más de un profesor.

#### 2.3.4 Rol de Profesor
El atributo `Specialization` del profesor especifica si es de teoría, práctica, un auxiliar u otra descripción adicional relevante.

## 3. Requerimientos Funcionales

### 3.1 Autenticación
- [x] Implementar sistema de login para controlar el acceso de usuarios.

### 3.2 Autorización
- [x] Incluir al menos dos tipos de usuarios: Alumnos y Profesores.
- [ ] Asignar funcionalidades específicas a cada tipo de usuario.

### 3.3 Gestión de Entidades (ABMs)
- [ ] Implementar ABMs (Alta, Baja, Modificación) para al menos 6 entidades.
- [ ] Incluir filtros de búsqueda en al menos uno de los ABMs.

### 3.4 Reportes
- [ ] Generar al menos 2 reportes (con opción a gráficos).
   - Los reportes deben generarse como documentos exportables con formato pdf.

## 4. Requerimientos Técnicos

### 4.1 Plataforma
- [x] Compatible con aplicaciones de escritorio.
- [ ] Compatible con aplicaciones web.

### 4.2 Acceso a Datos
- [ ] Usar ADO.NET en al menos una operación de acceso a datos.
- [x] Implementar Entity Framework para el resto de las operaciones de datos.

### 4.3 Validaciones
- [ ] Incluir validaciones en la UI y en el modelo de dominio o lógica de negocio.

---

## 5. **Enlaces Útiles**
- 📢 [Anuncios](https://github.com/MVRU/TPI-NET/discussions/categories/anuncios) - Actualizaciones importantes sobre el proyecto.
- ❓ [Q&A](https://github.com/MVRU/TPI-NET/discussions/categories/q-a) - Preguntas frecuentes sobre el proyecto.
- 💡 [Sugerencias](https://github.com/MVRU/TPI-NET/discussions/categories/ideas) - Lugar para enviar sugerencias y mejoras.
- 📋 [Kanban Project](https://github.com/users/MVRU/projects/4) - Kanban con las tareas del proyecto.
- 🏆 [Milestones](https://github.com/MVRU/TPI-NET/milestones) - Seguimiento de hitos del proyecto.