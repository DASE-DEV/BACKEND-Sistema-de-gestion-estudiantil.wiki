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

* **Tabla Usuarios:**
* *Campos principales:*
    - `id:` identificador único del usuario.
    - `name:` nombre del usuario.
    - `lastname:` apellido del usuario.
    - `email:` email del usuario.
    - `password:` contraseña del usuario (hash).
* *Relaciones*
    - Un usuario puede tener varios roles.
    - Un usuario puede tener varias materias.

* **Tabla Roles:**
* *Campos principales:*
    - `id:` identificador único del rol.
    - `name:` nombre del rol.
* *Relaciones*
    - Un rol puede ser de varios usuarios.

* **Tabla Usuario_Rol:**
* *Campos principales:*
    - `usuario_id:` identificador único del usuario relacionado.
    - `role_id:` identificador único del rol relacionado.

* **Tabla Programas:**
* *Campos principales:*
    - `id:` identificador único del programa.
    - `name:` nombre del programa.
    - `description:` descripción breve del programa.
* *Relaciones*
    - Un programa puede tener varias materias.
    - Un programa puede tener varios profesores.
    - Un programa puede tener varios estudiantes.

* **Tabla Materias:**
* *Campos principales:*
    - `id:` identificador único de la materia.
    - `programa_id:` identificador del programa relacionado.
    - `name:` nombre de la materia.
    - `description:` descripción breve de la materia.
* *Relaciones*
    - Muchas materias pueden estar en un programa.
    - Muchas materias pueden ser vistas por un estudiante.
    - Una materia puede ser dada por un profesor.
    - Una materia puede tener muchas actividades.

* **Tabla Materia_Profesor:**
* *Campos principales:*
    - `materia_id:` identificador único de la materia relacionada.
    - `profesor_id:` identificador único del profesor relacionado.

* **Tabla Materia_Estudiante:**
* *Campos principales:*
    - `materia_id:` identificador único de la materia relacionada.
    - `estudiante_id:` identificador único del estudiante relacionado.

* **Tabla Actividades:**
* *Campos principales:*
    - id: identificador único de la actividad.
    - materia_id: identificador único de la materia relacionada.
    - titulo: titulo de la actividad.
    - descripcion: descripción de la actividad asignada.
    - fecha_publicacion: fecha en que se publicó la actividad.
    - fecha_entrega: fecha en que se debe entregar la actividad.
* *Relaciones*
    - Pueden haber varias actividades en una materia.
    - Una materia puede tener multiples entregas.

* **Tabla Entregas:**
* *Campos principales:*
    - id: identificador único de la entrega.
    - estudiante_id: identificador único del estudiante relacionado.
    - actividad_id: identificador único de la actividad relacionada.
    - archivo_url: url de la entrega o solución de la actividad.
    - comentarios: sección de comentarios adicionales acerca de la entrega.
    - fecha_entrega: fecha en que se entrego la solución de la actividad (entrega).
    - calificacion: feedback del profesor o nota para la entrega.
* *Relaciones*
    - Un usuario puede hacer varias entregas.
    - Una actividad puede contener varias entregas.


## **Script de creación de la base de datos:**

```sql
CREATE TABLE Usuarios (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    lastname VARCHAR(50) NOT NULL,
    email VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL
);

CREATE TABLE Roles (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE Usuario_Rol (
    usuario_id INT,
    role_id INT,
    PRIMARY KEY (usuario_id, role_id),
    FOREIGN KEY (usuario_id) REFERENCES Usuarios(id) ON DELETE CASCADE,
    FOREIGN KEY (role_id) REFERENCES Roles(id) ON DELETE CASCADE
);

CREATE TABLE Programas (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    description TEXT
);

CREATE TABLE Materias (
    id INT PRIMARY KEY AUTO_INCREMENT,
    programa_id INT,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    anio VARCHAR(10),
    semestre VARCHAR(10),
    FOREIGN KEY (programa_id) REFERENCES Programas(id) ON DELETE SET NULL
);

CREATE TABLE Materia_Profesor (
    materia_id INT,
    profesor_id INT,
    PRIMARY KEY (materia_id, profesor_id),
    FOREIGN KEY (materia_id) REFERENCES Materias(id) ON DELETE CASCADE,
    FOREIGN KEY (profesor_id) REFERENCES Usuarios(id) ON DELETE CASCADE
);

CREATE TABLE Materia_Estudiante (
    materia_id INT,
    estudante_id INT,
    PRIMARY KEY (materia_id, estudante_id),
    FOREIGN KEY (materia_id) REFERENCES Materias(id) ON DELETE CASCADE,
    FOREIGN KEY (estudante_id) REFERENCES Usuarios(id) ON DELETE CASCADE
);

CREATE TABLE Actividades (
    id INT PRIMARY KEY AUTO_INCREMENT,
    materia_id INT,
    titulo VARCHAR(100) NOT NULL,
    descripcion TEXT,
    fecha_publicacion TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    fecha_entrega TIMESTAMP,
    FOREIGN KEY (materia_id) REFERENCES Materias(id) ON DELETE CASCADE
);

CREATE TABLE Entregas (
    id INT PRIMARY KEY AUTO_INCREMENT,
    actividad_id INT,
    estudiante_id INT,
    archivo_url VARCHAR(255),
    comentarios TEXT,
    fecha_entrega TIMESTAMP,
    calificación DECIMAL(5,2),
    FOREIGN KEY (actividad_id) REFERENCES Actividades(id) ON DELETE CASCADE,
    FOREIGN KEY (estudiante_id) REFERENCES Usuarios(id) ON DELETE CASCADE
);
```