# Sistema de Gestión Comunitaria

## Descripción General

Este sistema es una aplicación web desarrollada con **FastAPI** que implementa una arquitectura en capas para la gestión de una comunidad indígena. El sistema maneja usuarios, familias, parcialidades, reuniones, asistencias, publicaciones y reportes, siguiendo patrones de diseño como Repository Pattern y Factory Pattern para asegurar la mantenibilidad y escalabilidad del código.

## Arquitectura del Sistema

### Patrón de Capas

El sistema está organizado en las siguientes capas:

1. **Capa de Controladores (API Gateway)**: Expone los endpoints REST
2. **Capa de Negocio (Managers)**: Contiene la lógica de negocio
3. **Capa de Acceso a Datos (Repositories)**: Maneja la persistencia de datos
4. **Capa de Abstracción (Interfaces)**: Define contratos entre capas

### Patrones de Diseño Implementados

- **Repository Pattern**: Abstrae el acceso a datos
- **Factory Pattern**: Gestiona la creación de repositorios
- **Dependency Injection**: Inyecta dependencias entre capas
- **Interface Segregation**: Separa responsabilidades mediante interfaces

## Módulos del Sistema

### 1. Gestión de Usuarios y Familias

**Entidades Principales:**
- **Usuario**: Representa los usuarios del sistema con autenticación
- **Persona**: Individuos de la comunidad
- **Familia**: Grupos familiares
- **Parcialidad**: Divisiones territoriales/administrativas

**Managers:**
- `PersonaManager`: Gestiona el CRUD de personas y asignación a familias
- `FamiliaManager`: Administra las familias y carga masiva por Excel
- `ParcialidadManager`: Maneja las parcialidades del territorio

**Funcionalidades:**
- Creación, actualización y eliminación de entidades
- Paginación y filtrado de datos
- Carga masiva mediante archivos Excel
- Validaciones de negocio

### 2. Gestión de Reuniones y Asistencias

**Entidades Principales:**
- **Reunión**: Eventos programados de la comunidad
- **Asistencia**: Registro de participación en reuniones

**Managers:**
- `ReunionManager`: Administra reuniones con validaciones de horarios
- `AsistenciaManager`: Gestiona la asistencia a reuniones

**Funcionalidades:**
- Programación de reuniones con validación de conflictos
- Generación de códigos QR para asistencia
- Registro de asistencia individual y masiva
- Consulta de participantes por reunión

### 3. Gestión de Publicaciones

**Entidades Principales:**
- **Publicación**: Contenido informativo para la comunidad
- **Foto**: Imágenes asociadas a publicaciones

**Manager:**
- `IndexManager`: Administra publicaciones y sus fotografías asociadas

**Funcionalidades:**
- Creación de publicaciones con múltiples fotos
- Actualización de contenido y gestión de imágenes
- Eliminación segura de publicaciones y archivos
- Consulta paginada con filtros

### 4. Sistema de Reportes

**Manager:**
- `ReporteManager`: Genera reportes en diferentes formatos

**Funcionalidades:**
- Exportación de datos de personas en formato CSV
- Reportes de asistencia por reunión en Excel
- Integración con múltiples repositorios para datos completos

### 5. API Gateway y Autenticación

**Controladores:**
- `UserController`: Autenticación y gestión de usuarios
- `PersonaController`: API REST para personas
- `FamiliaController`: API REST para familias
- `AsistenciaController`: API REST para asistencias

**Servicios Core:**
- `JwtService`: Gestión de tokens JWT
- `HashingService`: Encriptación de contraseñas
- `EmailService`: Envío de correos electrónicos

## Estructura de Datos

### Jerarquía de Repositorios

```
IBaseRepository<T, ID>
├── BaseRepository<T, M, ID> (Abstract)
│   ├── PersonaRepository
│   ├── FamiliaRepository
│   ├── ParcialidadRepository
│   ├── UsuarioRepository
│   ├── ReunionRepository
│   ├── AsistenciaRepository
│   ├── PublicacionRepository
│   └── FotoRepository
```

### Factory Pattern

La clase `RepositoryFactory` centraliza la creación de instancias de repositorios, implementando un registro que mapea interfaces con sus implementaciones concretas.

## Características Técnicas

### Validaciones de Negocio

- **Reuniones**: Validación de conflictos de horarios y fechas
- **Personas**: Verificación de datos únicos y consistencia familiar
- **Familias**: Validación de estructura y miembros
- **Asistencias**: Prevención de registros duplicados

### Gestión de Archivos

- Subida y procesamiento de imágenes para publicaciones
- Carga masiva mediante archivos Excel
- Eliminación segura de archivos del sistema

### Paginación y Filtros

- Sistema unificado de paginación en todos los módulos
- Filtros dinámicos aplicables a consultas
- Optimización de consultas a base de datos

### Seguridad

- Autenticación JWT
- Encriptación de contraseñas con hash seguro
- Recuperación de contraseñas vía email
- Validación de permisos por endpoint

## Tecnologías Utilizadas

- **Backend**: FastAPI (Python)
- **ORM**: SQLAlchemy
- **Base de Datos**: Compatible con múltiples SGBD
- **Autenticación**: JWT (JSON Web Tokens)
- **Documentación**: Swagger/OpenAPI automático
- **Exportación**: Pandas (CSV/Excel)
- **Email**: SMTP integrado

## Ventajas de la Arquitectura

1. **Separación de Responsabilidades**: Cada capa tiene una función específica
2. **Testabilidad**: Las interfaces permiten fácil mocking y testing
3. **Escalabilidad**: Nuevas funcionalidades se pueden agregar sin afectar el código existente
4. **Mantenibilidad**: Código organizado y fácil de mantener
5. **Reutilización**: Componentes reutilizables entre módulos
6. **Flexibilidad**: Fácil cambio de implementaciones sin afectar el negocio

## Casos de Uso Principales

### Gestión Comunitaria
- Registro y administración de miembros de la comunidad
- Organización por familias y parcialidades
- Seguimiento genealógico y territorial

### Organización de Eventos
- Programación de reuniones comunitarias
- Control de asistencia con códigos QR
- Reportes de participación

### Comunicación Interna
- Publicación de noticias e información relevante
- Gestión de contenido multimedia
- Archivo histórico de publicaciones

### Análisis y Reportes
- Reportes demográficos de la comunidad
- Estadísticas de participación en eventos
- Exportación de datos para análisis externos

## Diagramas de Clases

### 1. Gestión de Usuarios y Familias

Este diagrama muestra la estructura para la gestión de personas, familias, parcialidades y usuarios del sistema. Los managers implementan la lógica de negocio mientras que los repositorios manejan la persistencia de datos.

```mermaid
classDiagram
    %% Manager Classes
    class FamiliaManager {
        -familia_repository: IFamiliaRepository
        -logger: logging.Logger
        +create(data: FamiliaCreate) EstadoResponse
        +delete(familia_id: int) EstadoResponse
        +get_familias(page: int, page_size: int) PaginatedFamilias
        +get_familia(familia_id: int) FamiliaOut
        +upload_excel(file: UploadFile) CargaMasivaResponse
        -_validar_familia(data: FamiliaCreate) void
    }

    class ParcialidadManager {
        -parcialidad_repository: IParcialiadRepository
        -logger: logging.Logger
        +create(data: ParcialidadCreate) EstadoResponse
        +delete(parcialidad_id: int) EstadoResponse
        +get_parcialidades(page: int, page_size: int, filters: Dict) Any
        +get_parcialidad_by_id(id: int) Parcialidad
        +update_parcialidad_by_id(id: int, data: ParcialidadCreate) EstadoResponse
        +upload_excel(file: UploadFile) CargaMasivaResponse
        -_validar_parcialidad(data: ParcialidadCreate) void
    }

    class PersonaManager {
        -usuario_repository: IUsuarioRepository
        -persona_repository: IPersonaRepository
        -familia_repository: IFamiliaRepository
        -parcialidad_repository: IParcialiadRepository
        -logger: logging.Logger
        +create_persona(data: PersonaCreate) EstadoResponse
        +update_persona(id: str, data: PersonaUpdate) EstadoResponse
        +delete_persona(id: str) EstadoResponse
        +get_personas(page: int, page_size: int, filters: Dict) PaginatedPersonas
        +get_persona(id: str) Persona
        +assing_familia_persona(data: AssingFamilia) AsignacionFamiliaResponse
        +upload_excel(file: UploadFile) CargaMasivaResponse
        -_update_familia_members(id_old: int, id_new: int) void
        -_validar_persona(data: PersonaCreate) Familia
    }

    %% Repository Base Classes
    class IBaseRepository~T, ID~ {
        <<interface>>
        +get(id: ID) Optional~T~
        +get_all(skip: int, limit: int) List~T~
        +create(obj_in: T) T
        +update(id: ID, obj_in: T) Optional~T~
        +delete(id: ID) bool
        +paginate(page: int, page_size: int, query) Dict
    }

    class BaseRepository~T, M, ID~ {
        <<abstract>>
        -model: Type~M~
        -db: Session
        -_commit_with_handling() void
        -_commit_and_refresh(db_obj: M) void
        +get(id: ID) Optional~M~
        +get_all(skip: int, limit: int) List~M~
        +create(obj_in: Union~T, M~) M
        +update(id: ID, obj_in: Union~BaseModel, M~) Optional~M~
        +delete(id: ID) bool
        +paginate(page: int, page_size: int, query) dict
        +apply_filters(session: Session, model: Type, filters: Dict) Query
    }

    %% Repository Interfaces
    class IFamiliaRepository {
        <<interface>>
        +bulk_insert(familias: List~FamiliaCreate~) int
    }

    class IParcialiadRepository {
        <<interface>>
        +find_by_name(name: str) Parcialidad
        +find_by_params(page: int, page_size: int, filters: Dict) PaginatedParcialidad
        +bulk_insert(parcialidades: List) int
    }

    class IPersonaRepository {
        <<interface>>
        +find_familia_members(id: int) int
        +find_all_personas(page: int, page_size: int, filters: Dict) PaginatedPersonas
        +bulk_insert(personas: List~PersonaCreate~) int
    }

    class IUsuarioRepository {
        <<interface>>
        +get_by_email(email: str) Optional~Usuario~
        +update_password(email: str, password: str) Optional~Usuario~
    }

    %% Repository Implementations
    class FamiliaRepository {
        +bulk_insert(familias: List~FamiliaCreate~) int
    }

    class ParcialidadRepository {
        +find_by_name(name: str) Parcialidad
        +find_by_params(page: int, page_size: int, filters: Dict) Any
        +bulk_insert(parcialidades: List) int
    }

    class PersonaRepository {
        +find_familia_members(id_familia: int) int
        +find_all_personas(page: int, page_size: int, filters: Dict) Any
        +bulk_insert(personas: List~PersonaCreate~) int
    }

    class UsuarioRepository {
        +get_by_email(email: str) Optional~Usuario~
        +update_password(email: str, password: str) Optional~Usuario~
    }

    %% Factory Class
    class RepositoryFactory {
        -db: Session
        -_registry: dict~Type, Type~
        +get_repository(interface: Type~T~) T
    }

    %% Relationships - Inheritance
    IBaseRepository <|-- BaseRepository
    IBaseRepository <|-- IFamiliaRepository
    IBaseRepository <|-- IParcialiadRepository  
    IBaseRepository <|-- IPersonaRepository
    IBaseRepository <|-- IUsuarioRepository

    BaseRepository <|-- FamiliaRepository
    BaseRepository <|-- ParcialidadRepository
    BaseRepository <|-- PersonaRepository
    BaseRepository <|-- UsuarioRepository

    IFamiliaRepository <|-- FamiliaRepository
    IParcialiadRepository <|-- ParcialidadRepository
    IPersonaRepository <|-- PersonaRepository
    IUsuarioRepository <|-- UsuarioRepository

    %% Relationships - Dependencies
    FamiliaManager --> IFamiliaRepository : uses
    ParcialidadManager --> IParcialiadRepository : uses
    PersonaManager --> IUsuarioRepository : uses
    PersonaManager --> IPersonaRepository : uses
    PersonaManager --> IFamiliaRepository : uses
    PersonaManager --> IParcialiadRepository : uses

    RepositoryFactory --> IUsuarioRepository : creates
    RepositoryFactory --> IPersonaRepository : creates
    RepositoryFactory --> IFamiliaRepository : creates
    RepositoryFactory --> IParcialiadRepository : creates
```

**Explicación del Diagrama:**
- **FamiliaManager**: Gestiona las operaciones CRUD de familias, incluyendo carga masiva por Excel
- **ParcialidadManager**: Administra las divisiones territoriales con búsqueda por nombre y filtros
- **PersonaManager**: Coordina múltiples repositorios para gestionar personas y sus relaciones familiares
- **RepositoryFactory**: Implementa el patrón Factory para crear instancias de repositorios de manera centralizada

### 2. Gestión de Reuniones y Asistencias

Este diagrama representa el sistema de gestión de reuniones comunitarias y el control de asistencia, incluyendo validaciones de horarios y generación de códigos de acceso.

```mermaid
classDiagram
    %% Manager Classes
    class AsistenciaManager {
        -logger: Logger
        -asistencia_repository: IAsistenciaRepository
        -reunion_repository: IReunionRepository
        -persona_repository: IPersonaRepository
        +assign_assistance(reunion_id: int, data: AssingAsistencia) EstadoResponse
        +delete_assistance(reunion_id: int, persona_id: int) EstadoResponse
        +user_assing_assistance(reunion_id: int, data: UserAssingAsistencia) EstadoResponse
        +get_personas_with_asistencia(page: int, page_size: int, reunion_id: int) PaginatedAsistenciaPersonas
        +get_asistencia_persona(persona_id: int, reunion_id: int) AsistenciaIndividual
    }

    class ReunionManager {
        -logger: Logger
        -reunion_repository: IReunionRepository
        +create(data: ReunionCreate) EstadoResponse
        +get(reunion_id: int) Reunion
        +get_all(page: int, page_size: int, filters: ReunionFilter) List~Reunion~
        +update(reunion_id: int, data: ReunionUpdate) EstadoResponse
        +delete(reunion_id: int) EstadoResponse
        +generate_asistencia_code(reunion_id: int) EstadoResponse
        +delete_asistencia_code(reunion_id: int) EstadoResponse
        -_validar_hora_actual(fecha: date, hora: time, accion: str) void
    }

    %% Repository Base Classes
    class IBaseRepository~T, ID~ {
        <<interface>>
        +get(id: ID) Optional~T~
        +get_all(skip: int, limit: int) List~T~
        +create(obj_in: T) T
        +update(id: ID, obj_in: T) Optional~T~
        +delete(id: ID) bool
        +paginate(page: int, page_size: int, query) Dict
    }

    class BaseRepository~T, M, ID~ {
        <<abstract>>
        -model: Type~M~
        -db: Session
        -_commit_with_handling() void
        -_commit_and_refresh(db_obj: M) void
        +get(id: ID) Optional~M~
        +get_all(skip: int, limit: int) List~M~
        +create(obj_in: Union~T, M~) M
        +update(id: ID, obj_in: Union~BaseModel, M~) Optional~M~
        +delete(id: ID) bool
        +paginate(page: int, page_size: int, query) dict
        +apply_filters(session: Session, model: Type, filters: Dict) Query
    }

    %% Repository Interfaces
    class IAsistenciaRepository {
        <<interface>>
        +get_by_reunion_and_persona(reunion_id: int, persona_id: int) Optional~Asistencia~
        +get_personas_with_asistencia(page: int, page_size: int, reunion_id: int) List~Dict~
    }

    class IPersonaRepository {
        <<interface>>
    }

    class IReunionRepository {
        <<interface>>
        +existe_conflicto_reunion(fecha: date, hora_inicio: time, hora_final: time, reunion_id: int) bool
        +find_all_reunion(page: int, page_size: int, filters: Dict) PaginatedReunion
    }

    %% Repository Implementations
    class AsistenciaRepository {
        +get_by_reunion_and_persona(reunion_id: int, persona_id: int) Optional~Asistencia~
        +get_personas_with_asistencia(page: int, page_size: int, reunion_id: int) PaginatedAsistenciaPersonas
    }

    class PersonaRepository {
    }

    class ReunionRepository {
        +existe_conflicto_reunion(fecha: date, hora_inicio: time, hora_final: time, reunion_id: int) bool
        +find_all_reunion(page: int, page_size: int, filters: Dict) PaginatedReunion
    }

    %% Factory Class
    class RepositoryFactory {
        -db: Session
        -_registry: dict~Type, Type~
        +get_repository(interface: Type~T~) T
    }

    %% Relationships - Inheritance
    IBaseRepository <|-- BaseRepository
    IBaseRepository <|-- IAsistenciaRepository
    IBaseRepository <|-- IPersonaRepository
    IBaseRepository <|-- IReunionRepository

    BaseRepository <|-- AsistenciaRepository
    BaseRepository <|-- PersonaRepository
    BaseRepository <|-- ReunionRepository

    IAsistenciaRepository <|-- AsistenciaRepository
    IPersonaRepository <|-- PersonaRepository
    IReunionRepository <|-- ReunionRepository

    %% Relationships - Dependencies
    AsistenciaManager --> IAsistenciaRepository : uses
    AsistenciaManager --> IReunionRepository : uses
    AsistenciaManager --> IPersonaRepository : uses
    
    ReunionManager --> IReunionRepository : uses

    RepositoryFactory --> IAsistenciaRepository : creates
    RepositoryFactory --> IPersonaRepository : creates
    RepositoryFactory --> IReunionRepository : creates
```

**Explicación del Diagrama:**
- **ReunionManager**: Administra reuniones con validaciones de conflictos de horarios y gestión de códigos QR
- **AsistenciaManager**: Controla el registro de asistencia tanto individual como masiva
- **IReunionRepository**: Define métodos especializados para detectar conflictos de horarios
- **IAsistenciaRepository**: Maneja consultas específicas de asistencia por reunión y persona

### 3. Gestión de Publicaciones

Este diagrama muestra el sistema de gestión de contenido, incluyendo publicaciones con múltiples fotografías asociadas.

```mermaid
classDiagram
    %% Manager Class
    class IndexManager {
        -logger: logging.Logger
        -publicacion_repository: IPublicacionRepository
        -foto_repository: IFotoRepository
        +create_publicacion(titulo: str, contenido: str, fotos: List~UploadFile~) EstadoResponse
        +consultar_publicaciones(page: int, page_size: int, filters: Dict) Any
        +get_foto_by_id(foto_id: int) Response
        +update_publicacion(publicacion_id: int, body: PublicacionUpdate) EstadoResponse
        +agregar_fotos_a_publicacion(publicacion_id: int, fotos: List~UploadFile~) EstadoResponse
        +eliminar_foto(foto_id: int) EstadoResponse
        +eliminar_publicacion_y_fotos(publicacion_id: int) EstadoResponse
    }

    %% Repository Base Classes
    class IBaseRepository~T, ID~ {
        <<interface>>
        +get(id: ID) Optional~T~
        +get_all(skip: int, limit: int) List~T~
        +create(obj_in: T) T
        +update(id: ID, obj_in: T) Optional~T~
        +delete(id: ID) bool
    }

    class BaseRepository~T, M, ID~ {
        <<abstract>>
        -model: Type~M~
        -db: Session
        -pk: Primary_Key
        -_commit_with_handling() void
        -_commit_and_refresh(db_obj: M) void
        +get(id: ID) Optional~M~
        +get_all(skip: int, limit: int) List~M~
        +create(obj_in: Union~T, M~) M
        +update(id: ID, obj_in: Union~BaseModel, M~) Optional~M~
        +delete(id: ID) bool
        +paginate(page: int, page_size: int, query) dict
        +apply_filters(session: Session, model: Type, filters: Dict) Query
    }

    %% Repository Interfaces
    class IPublicacionRepository {
        <<interface>>
        +find_all_publicaciones(page: int, page_size: int, filters: Dict) Any
    }

    class IFotoRepository {
        <<interface>>
        +get_by_publicacion_id(publicacion_id: int) List~Foto~
        +count_by_publicacion_id(publicacion_id: int) int
        +delete_by_publicacion_id(publicacion_id: int) int
    }

    %% Repository Implementations
    class PublicacionRepository {
        +find_all_publicaciones(page: int, page_size: int, filters: Dict) Any
    }

    class FotoRepository {
        +get_by_publicacion_id(publicacion_id: int) List~Foto~
        +count_by_publicacion_id(publicacion_id: int) int
        +delete_by_publicacion_id(publicacion_id: int) int
    }

    %% Factory Class
    class RepositoryFactory {
        -db: Session
        -_registry: dict~Type, Type~
        +get_repository(interface: Type~T~) T
    }

    %% Relationships - Inheritance
    IBaseRepository <|-- BaseRepository
    IBaseRepository <|-- IPublicacionRepository
    IBaseRepository <|-- IFotoRepository

    BaseRepository <|-- PublicacionRepository
    BaseRepository <|-- FotoRepository

    IPublicacionRepository <|-- PublicacionRepository
    IFotoRepository <|-- FotoRepository

    %% Relationships - Dependencies
    IndexManager --> IPublicacionRepository : uses
    IndexManager --> IFotoRepository : uses

    RepositoryFactory --> IPublicacionRepository : creates
    RepositoryFactory --> IFotoRepository : creates
```

**Explicación del Diagrama:**
- **IndexManager**: Coordina la gestión de publicaciones y sus fotografías asociadas
- **IFotoRepository**: Define operaciones específicas para fotos relacionadas con publicaciones
- **Gestión de archivos**: El sistema maneja la subida, almacenamiento y eliminación segura de imágenes
- **Relación uno-a-muchos**: Una publicación puede tener múltiples fotos asociadas

### 4. Sistema de Reportes

Este diagrama representa el sistema de generación de reportes que integra datos de múltiples fuentes.

```mermaid
classDiagram
    %% ========================================
    %% CAPA DE NEGOCIO - MANAGERS
    %% ========================================
    
    class ReporteManager {
        -logger: Logger
        -persona_repository: IPersonaRepository
        -asistencia_repository: IAsistenciaRepository
        -reunion_repository: IReunionRepository
        +export_personas_csv() StringIO
        +export_asistencia_excel(reunion_id: int) StringIO
    }

    %% ========================================
    %% CAPA DE ABSTRACCIÓN - BASE
    %% ========================================
    
    class IBaseRepository~T, ID~ {
        <<interface>>
        +get(id: ID) Optional~T~
        +get_all(skip: int, limit: int) List~T~
        +create(obj_in: T) T
        +update(id: ID, obj_in: T) Optional~T~
        +delete(id: ID) bool
        +paginate(page: int, page_size: int, query) Dict
    }

    class BaseRepository~T, M, ID~ {
        <<abstract>>
        -model: Type~M~
        -db: Session
        -_commit_with_handling() void
        -_commit_and_refresh(db_obj: M) void
        +get(id: ID) Optional~M~
        +create(obj_in: Union~T, M~) M
        +update(id: ID, obj_in: Union~BaseModel, M~) Optional~M~
        +delete(id: ID) bool
        +paginate(page: int, page_size: int, query) dict
        +apply_filters(session: Session, model: Type, filters: Dict) Query
    }

    %% ========================================
    %% INTERFACES ESPECÍFICAS - FILA 1
    %% ========================================
    
    class IAsistenciaRepository {
        <<interface>>
        +get_by_reunion_and_persona(reunion_id: int, persona_id: int) Optional~Asistencia~
        +get_personas_by_reunion(reunion_id: int) List~Persona~
    }

    class IPersonaRepository {
        <<interface>>
        +find_familia_members(id: int) int
        +find_personas_familia_info() List~Dict~
    }

    class IReunionRepository {
        <<interface>>
        +existe_conflicto_reunion(fecha: date, hora_inicio: time, hora_final: time, reunion_id: int) bool
    }

    %% ========================================
    %% INTERFACES ESPECÍFICAS - FILA 2
    %% ========================================
    
    class IFamiliaRepository {
        <<interface>>
    }

    class IParcialiadRepository {
        <<interface>>
        +find_by_name(name: str) Parcialidad
    }

    class IUsuarioRepository {
        <<interface>>
        +get_by_email(email: str) Optional~Usuario~
        +update_password(email: str, password: str) Optional~Usuario~
    }

    %% ========================================
    %% IMPLEMENTACIONES - FILA 1
    %% ========================================
    
    class AsistenciaRepository {
        +get_by_reunion_and_persona(reunion_id: int, persona_id: int) Optional~Asistencia~
        +get_personas_by_reunion(reunion_id: int) List~Persona~
    }

    class PersonaRepository {
        +find_familia_members(id_familia: int) int
        +find_personas_familia_info() List~Dict~
    }

    class ReunionRepository {
        +existe_conflicto_reunion(fecha: date, hora_inicio: time, hora_final: time, reunion_id: int) bool
    }

    %% ========================================
    %% IMPLEMENTACIONES - FILA 2
    %% ========================================
    
    class FamiliaRepository {
    }

    class ParcialidadRepository {
        +find_by_name(name: str) Parcialidad
        +find_by_params(page: int, page_size: int, filters: Dict) Any
    }

    class UsuarioRepository {
        +get_by_email(email: str) Optional~Usuario~
        +update_password(email: str, password: str) Optional~Usuario~
    }

    %% ========================================
    %% FACTORY
    %% ========================================
    
    class RepositoryFactory {
        -db: Session
        -_registry: dict~Type, Type~
        +get_repository(interface: Type~T~) T
    }

    %% ========================================
    %% HERENCIA BASE - SEPARADAS
    %% ========================================
    
    IBaseRepository <|-- BaseRepository : extends
    
    IBaseRepository <|-- IAsistenciaRepository : extends
    IBaseRepository <|-- IPersonaRepository : extends
    IBaseRepository <|-- IReunionRepository : extends
    
    IBaseRepository <|-- IFamiliaRepository : extends  
    IBaseRepository <|-- IParcialiadRepository : extends
    IBaseRepository <|-- IUsuarioRepository : extends

    %% ========================================
    %% IMPLEMENTACIONES DE BASE - SEPARADAS
    %% ========================================
    
    BaseRepository <|-- AsistenciaRepository : extends
    BaseRepository <|-- PersonaRepository : extends
    BaseRepository <|-- ReunionRepository : extends
    
    BaseRepository <|-- FamiliaRepository : extends
    BaseRepository <|-- ParcialidadRepository : extends
    BaseRepository <|-- UsuarioRepository : extends

    %% ========================================
    %% CONTRATOS - SEPARADAS POR GRUPOS
    %% ========================================
    
    IAsistenciaRepository <|.. AsistenciaRepository : implements
    IPersonaRepository <|.. PersonaRepository : implements
    IReunionRepository <|.. ReunionRepository : implements
    
    IFamiliaRepository <|.. FamiliaRepository : implements
    IParcialiadRepository <|.. ParcialidadRepository : implements
    IUsuarioRepository <|.. UsuarioRepository : implements

    %% ========================================
    %% DEPENDENCIAS DEL MANAGER - CLARAS
    %% ========================================
    
    ReporteManager ..> IPersonaRepository : usa
    ReporteManager ..> IAsistenciaRepository : usa  
    ReporteManager ..> IReunionRepository : usa

    %% ========================================
    %% FACTORY - LÍNEAS DIRECTAS
    %% ========================================
    
    RepositoryFactory ..> AsistenciaRepository : crea
    RepositoryFactory ..> PersonaRepository : crea
    RepositoryFactory ..> ReunionRepository : crea
    RepositoryFactory ..> FamiliaRepository : crea
    RepositoryFactory ..> ParcialidadRepository : crea
    RepositoryFactory ..> UsuarioRepository : crea
```

**Explicación del Diagrama:**
- **ReporteManager**: Centraliza la generación de reportes utilizando múltiples repositorios
- **Integración de datos**: Combina información de personas, asistencias y reuniones
- **Formatos múltiples**: Genera reportes en CSV para personas y Excel para asistencias
- **Arquitectura completa**: Muestra todos los repositorios disponibles en el sistema

### 5. API Gateway y Servicios Core

Este diagrama representa la capa de presentación y los servicios fundamentales del sistema.

```mermaid
classDiagram
    %% Controllers (FastAPI Routers)
    class AsistenciaController {
        +assign_asistencia()
        +delete_asistencia()
        +get_personas_with_asistencia()
    }

    class FamiliaController {
        +create_familia()
        +delete_familia()
        +list_familias()
        +upload_excel()
    }

    class PersonaController {
        +create_persona()
        +update_persona()
        +delete_persona()
        +list_personas()
        +upload_excel()
    }

    class UserController {
        +login()
        +create()
        +delete()
        +password_recovery()
    }

    %% Business Logic Layer (Managers/Services)
    class AsistenciaManager {
        -client_asistencia: IClientAsistencia
        +assign_asistencia()
        +delete_asistencia()
        +get_personas_with_asistencia()
    }

    class FamiliaManager {
        -client: IClientFamilia
        +create_familia()
        +delete_familia()
        +upload_excel()
    }

    class PersonaManager {
        -client_personas: IClientPersonas
        +create_person()
        +update_person()
        +delete_person()
        +upload_excel()
    }

    class UserManager {
        -jwt_service: IJwtService
        -hashing_service: IHashingService
        -usuario_repository: IUsuarioRepository
        -email_service: IEmailService
        +login()
        +create_user()
        +delete_user()
        +password_recovery()
    }

    %% Core Services
    class EmailService {
        +send_email_recovery_password()
        +send_email_create()
    }

    class HashingService {
        +hash_password()
        +verify_password()
    }

    class JwtService {
        +create_jwt_token()
        +decode_jwt_token()
    }

    %% Data Access Layer
    class BaseRepository~T, ID~ {
        #model: Type
        #db: Session
        +get()
        +create()
        +update()
        +delete()
        +paginate()
    }

    class UsuarioRepository {
        +get_by_email()
        +update_password()
        +find_all_user()
    }

    class PersonaRepository {
        +find_familia_members()
        +find_all_personas()
    }

    %% Interfaces
    class IEmailService {
        <<interface>>
        +send_email_recovery_password()*
    }

    class IJwtService {
        <<interface>>
        +create_jwt_token()*
        +decode_jwt_token()*
    }

    class IUsuarioRepository {
        <<interface>>
        +get_by_email()*
        +update_password()*
    }

    %% Relationships
    AsistenciaController --> AsistenciaManager
    FamiliaController --> FamiliaManager
    PersonaController --> PersonaManager
    UserController --> UserManager

    UserManager --> IJwtService
    UserManager --> IEmailService
    UserManager --> IUsuarioRepository

    EmailService ..|> IEmailService
    JwtService ..|> IJwtService
    UsuarioRepository ..|> IUsuarioRepository
    
    UsuarioRepository --|> BaseRepository
    PersonaRepository --|> BaseRepository
```

**Explicación del Diagrama:**
- **Controladores**: Exponen los endpoints REST y manejan las peticiones HTTP
- **UserManager**: Integra servicios de autenticación, hashing y notificaciones por email
- **Servicios Core**: Proporcionan funcionalidades transversales como JWT, encriptación y email
- **Separación de responsabilidades**: Cada servicio tiene una función específica y bien definida

Este sistema proporciona una solución integral para la gestión administrativa y social de comunidades, manteniendo la flexibilidad necesaria para adaptarse a diferentes necesidades organizacionales.