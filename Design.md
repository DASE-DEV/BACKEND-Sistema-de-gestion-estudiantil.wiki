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
├── EduLIM.sln
├── src
│   ├── EduLIM.Api
│   │   ├── Controllers/
│   │   ├── Middleware/
│   │   ├── Extensions/
│   │   ├── appsettings.json
│   │   └── Program.cs
│   │
│   ├── EduLIM.Application
│   │   ├── Services/
│   │   ├── DTOs/
│   │   ├── Interfaces/
│   │   ├── Mapping/
│   │   ├── Validators/
│   │   └── Exceptions/
│   │
│   ├── EduLIM.Domain
│   │   ├── Entities/
│   │   ├── Enums/
│   │   ├── Exceptions/
│   │   ├── Interfaces/
│   │   │   ├── Repositories/
│   │   │   └── Services/ (Optional Domain Services Interfaces)
│   │   └── Services/ (Optional Domain Services Implementations)
│   │
│   └── EduLIM.Infrastructure
│       ├── Data/
│       │   ├── Context/
│       │   ├── Migrations/
│       │   └── Configurations/ (EF Core Entity Configurations)
│       ├── Repositories/
│       ├── Identity/
│       ├── Extensions/
│       └── Services/ (Infrastructure specific services, e.g., concrete JWT service)
│
└── tests
    └── EduLIM.UnitTests
        ├── Application.Tests/
        ├── Domain.Tests/
        └── Infrastructure.Tests/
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

# Diseño de la base de datos

![Database Design](https://github.com/DASE-DEV/demo-repository/blob/main/assets/Database_EduLIM.png?raw=true)

### Descripción detallada de cada Tabla

* *Campos principales:*
    - id:
