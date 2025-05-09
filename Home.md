# EduLIM API Académica - API para la gestión cursos, programas, profesores y estudiantes del Instituto ELIM.


## [Design](Home/Design)

   - Architecture and data flow diagrams.
   - Design and documentation of the database structure.

# Tecnología del Backend: ASP .NET Core 9

Lenguaje: C#

Tipo de API: RESTful

ORM: Entity Framework Core

Base de datos: MySQL

Autenticación: JWT

Documentación de API: Swagger

## Arquitectura de la API
Clean Architecture

```text
src/
├── EduLIM.Api/                
│   ├── Controllers/            
│   ├── Program.cs              
│   └── appsettings.json        
│
├── EduLIM.Application/      
│   ├── DTOs/
│   ├── Interfaces/            
│   └── Services/
│
├── EduLIM.Domain/            
│   └── Models/
│
├── EduLIM.Infrastructure/    
│   ├── Data/
│   ├── Repositories/
│   └── Jwt/
```

## Endpoints REST principales

```text
| Recurso       | Método | Ruta                | Descripción                          |
|---------------|--------|---------------------|--------------------------------------|
| Inicio Sesión | POST   | `/api/auth/login`   | Inicia sesión y devuelve token JWT   |
| Registro      | POST   | `/api/auth/register`| Registra y crea el token JWT         |
| Estudiantes   | GET    | `/api/students`     | Lista todos los Estudiantes          |
| Estudiantes   | POST   | `/api/students`     | Crear Estudiantes                    |
| Profesores    | GET    | `/api/teachers`     | Lista todos los Profesores           |
| Profesores    | POST   | `/api/teachers`     | Crear Profesores                     |
| Cursos        | GET    | `/api/courses`      | Lista de cursos disponibles          |
| Cursos        | POST   | `/api/courses`      | Crear un nuevo curso                 |
| Asignaturas   | GET    | `/api/subjects`     | Lista de asignaturas por curso       |
| Asignaturas   | POST   | `/api/subjects`     | Crear asignaturas                    |
| Programas     | GET    | `/api/program`      | Programas educativos del instituto   |
| Programas     | POST   | `/api/program`      | Crear o actualizar un programa       |
```
## Requisitos funcionales del backend

- RF01: Permitir autenticación mediante email y contraseña.
- RF02: Validar JWT en cada request seguro.
- RF03: Permitir CRUD de planes, cursos y asignaturas.
- RF04: Proteger los endpoints por rol (claims).
- RF05: Conectar con base de datos relacional (MySQL).
- RF06: Exponer documentación de endpoints con Swagger.
- RF07: Permitir la gestión de usuarios por parte de administradores.

## Requisitos no funcionales del backend

- RNF01: La API debe responder en < 500ms para operaciones simples.
- RNF02: Manejo centralizado de excepciones.
- RNF03: Pruebas unitarias para controladores y servicios.

**EPICS.**

**Epic #1:** Autenticación y Autorización

Descripción:

Permitir el acceso seguro a la plataforma a través de autenticación con proveedores como Firebase y control de permisos por rol.

![Epic 1](https://github.com/DASE-DEV/demo-repository/blob/main/assets/Epica-1.png)

**Epic #2:** Gestión de Usuarios

Descripción:

Permitir a los superadministradores crear, importar, editar y asignar roles a usuarios del sistema (profesores, alumnos, soporte).

![Epica 2](https://github.com/DASE-DEV/demo-repository/blob/main/assets/Epica-2.png)

**Epic #3:** Gestión Académica

Descripción:

Permitir a los superadministradores crear y configurar programas, cursos y asignaturas, así como asignar profesores a ellas.

![Epica 3](https://github.com/DASE-DEV/demo-repository/blob/main/assets/Epica-3.png)

**Epic #4:** Gestión de Contenido por Profesor

Descripción:

Permitir a los profesores añadir y editar contenido dentro de las asignaturas que tienen asignadas, incluyendo actividades por periodo.

![Epica 4](https://github.com/DASE-DEV/demo-repository/blob/main/assets/Epica-4.png)

**Epic #5:** Visualización de Contenido por Alumnos

Descripción:

Permitir a los alumnos acceder al contenido educativo disponible en sus asignaturas y visualizar periodos, actividades y recursos.

![Epica 5](https://github.com/DASE-DEV/demo-repository/blob/main/assets/Epica-5.png)

