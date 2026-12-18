# Anexo B.1 · UML del servidor (backend FastAPI)

Diagramas del backend (`backend/app`, Python 3.12). Los repositorios son `Protocol` de Python: el contrato es estructural y cada implementación (PostgreSQL, BaseX o memoria) lo cumple sin heredar. Explicación de la API: [4 · Backend](4-Backend).

---

## B.1.1 Diagrama de paquetes (capas)

```mermaid
flowchart TB
    main["main.py<br/>crea la app, middleware y migraciones"]
    routers["routers/<br/>auth · personajes · casas · media · cache · export<br/>importacion · revision · xml · informes · logs · salud"]
    deps["deps.py<br/>contenedor · sesion_actual · requiere_roles"]
    servicios["servicios/<br/>personajes · importacion · normalizador · revision<br/>medios · xml_anuario · csv_io · cache · casas · informes"]
    repos["repos/<br/>base (Protocol) · postgres · basex · medios · memoria"]
    modelos["modelos/<br/>dominio · esquemas (Pydantic)"]
    core["core/<br/>config · security · errors · middleware · logging"]
    cont["contenedor.py<br/>construir_contenedor()"]
    PG[("PostgreSQL")]
    BX[("BaseX")]
    FS[("datos/media")]
    main --> routers
    main --> cont
    routers --> deps
    deps --> cont
    routers --> servicios
    servicios --> repos
    servicios --> modelos
    routers --> modelos
    repos --> PG
    repos --> BX
    repos --> FS
    routers --> core
    servicios --> core
```

---

## B.1.2 Diagrama de clases: contenedor y servicios

```mermaid
classDiagram
    direction LR
    class Contenedor {
        <<dataclass>>
        +Ajustes ajustes
        +RepositorioPersonajes personajes
        +RepositorioUsuarios usuarios
        +RepositorioImportaciones importaciones
        +RepositorioRevisiones revisiones
        +AlmacenXml almacen_xml
        +AlmacenMedios medios
        +ClientePotterDB cliente_potterdb
        +ServicioXml servicio_xml
        +ServicioPersonajes servicio_personajes
        +ServicioMedios servicio_medios
        +ServicioImportacion servicio_importacion
        +ServicioCache servicio_cache
        +ServicioCsv servicio_csv
        +ServicioRevision servicio_revision
    }
    class ServicioPersonajes {
        +listar(q, casa, rol, orden, pagina, tamano) Pagina
        +todos_con_filtro(q, casa, rol, orden) list
        +obtener(personaje_id) Personaje
        +obtener_por_slug(slug) Personaje
        +crear(alta) Personaje
        +actualizar(personaje_id, parche) Personaje
        +eliminar(personaje_id)
        +guardar_ubicacion(personaje_id, entrada) Personaje
    }
    class ServicioImportacion {
        +importar(solicitud) ImportacionResultado
    }
    class ClientePotterDB {
        +detalle(slug) dict
        +buscar(texto, casa, maximo) list
        +paginas() Iterator
        +descargar(url) tuple
    }
    class ServicioRevision {
        +listar(personaje_slug, estado) list
        +resolver(revision_id, decision, usuario) RevisionAplicada
    }
    class ServicioMedios {
        +guardar_retrato(id, contenido, content_type) Personaje
        +guardar_autorretrato(id, contenido, content_type) Personaje
        +guardar_video(id, contenido, content_type) Personaje
    }
    class ServicioXml {
        +sincronizar(personaje, estricto)
        +reindexar(personajes) dict
        +obtener(slug) str
        +leer_editorial(slug) Editorial
        +listar(casa, consulta) str
        +actualizar_editorial(personaje, entrada, usuario) tuple
        +validar(documento)
        +consulta_libre(xquery) str
    }
    class ServicioCsv {
        +exportar(q, casa, rol, orden) str
        +importar(contenido) dict
    }
    class ServicioCache {
        +construir() tuple
        +etag(contenido) str
    }

    Contenedor *-- ServicioPersonajes
    Contenedor *-- ServicioImportacion
    Contenedor *-- ServicioRevision
    Contenedor *-- ServicioMedios
    Contenedor *-- ServicioXml
    Contenedor *-- ServicioCsv
    Contenedor *-- ServicioCache
    Contenedor *-- ClientePotterDB
    ServicioPersonajes --> ServicioXml
    ServicioImportacion --> ClientePotterDB
    ServicioImportacion --> ServicioXml
    ServicioImportacion --> ServicioMedios
    ServicioRevision --> ServicioPersonajes
    ServicioMedios --> ServicioXml
    ServicioCsv --> ServicioPersonajes
    ServicioCsv --> ServicioXml
    ServicioCache --> ServicioXml
```

---

## B.1.3 Diagrama de clases: repositorios y almacenes

```mermaid
classDiagram
    direction TB
    class RepositorioPersonajes {
        <<Protocol>>
        +insertar(personaje) Personaje
        +obtener(id) Personaje
        +obtener_por_slug(slug) Personaje
        +listar(filtro) tuple
        +actualizar(id, cambios) Personaje
        +eliminar(id) Personaje
        +todas() list
        +upsert_importado(personaje, forzar_origen) str
        +asociar_medio(id, tipo, material)
        +guardar_ubicacion(id, ubicacion)
        +contar_por_casa() dict
    }
    class RepositorioUsuarios {
        <<Protocol>>
        +obtener_por_correo(correo) Usuario
        +crear(usuario) Usuario
        +hay_usuarios() bool
    }
    class RepositorioRevisiones {
        <<Protocol>>
        +guardar(pendiente)
        +obtener(id) Pendiente
        +listar(personaje_id, estado) list
        +pendientes_de(personaje_id) list
        +resolver(revision_id, estado, valor, usuario) Pendiente
    }
    class RepositorioImportaciones {
        <<Protocol>>
        +crear(importacion)
        +obtener(id) Importacion
        +actualizar(id, cambios)
        +en_curso() Importacion
    }
    class AlmacenXml {
        <<Protocol>>
        +str nombre
        +crear_si_falta(slug, documento) bool
        +fusionar_identidad(slug, nombre, casa, rol)
        +guardar_editorial(slug, fragmento)
        +obtener(slug) str
        +listar(casa, consulta) str
        +consulta(xquery) str
        +disponible() bool
    }
    class AlmacenMedios {
        +obtener(sha256) MaterialInfo
        +ruta(material) Path
        +ruta_miniatura(material) Path
        +guardar_imagen(contenido, tipo) MaterialInfo
        +guardar_video(contenido) MaterialInfo
        +eliminar(sha256)
    }
    class MaterialInfo {
        <<frozen dataclass>>
        +str sha256
        +str tipo
        +str mime
        +int bytes
        +str ruta
        +int duracion_s
        +str miniatura
        +str poster
    }
    RepositorioPersonajes <|.. PersonajesPostgres
    RepositorioPersonajes <|.. PersonajesMemoria
    RepositorioUsuarios <|.. UsuariosPostgres
    RepositorioUsuarios <|.. UsuariosMemoria
    RepositorioRevisiones <|.. RevisionesPostgres
    RepositorioRevisiones <|.. RevisionesMemoria
    RepositorioImportaciones <|.. ImportacionesPostgres
    RepositorioImportaciones <|.. ImportacionesMemoria
    AlmacenXml <|.. BaseXRest
    AlmacenXml <|.. XmlMemoria
    AlmacenMedios --> MaterialInfo
    RepositorioPersonajes ..> MaterialInfo
```

`construir_contenedor(ajustes)` elige las implementaciones `*Postgres` y `BaseXRest` cuando hay base de datos configurada, y las `*Memoria` y `XmlMemoria` en los tests.

---

## B.1.4 Diagrama de clases: seguridad, errores y trazas

```mermaid
classDiagram
    direction LR
    class Sesion {
        +UUID id
        +str correo
        +Rol rol
    }
    class Rol {
        <<StrEnum>>
        VISITANTE
        AUROR
        ADMIN
    }
    class security {
        <<módulo>>
        +hash_clave(clave) str
        +verificar_clave(hash_guardado, clave) bool
        +crear_token(usuario, ajustes) tuple
        +leer_token(token, ajustes) tuple
        +exigir_rol(rol, permitidos)
    }
    class deps {
        <<módulo>>
        +contenedor(request) Contenedor
        +sesion_actual(...) Sesion
        +requiere_roles(*permitidos)
        +editor
        +solo_admin
    }
    class ApiError {
        +str codigo
        +str mensaje
        +int estado
        +list detalles
    }
    class Exception
    class TrazadorMiddleware {
        +dispatch(request, call_next) Response
    }
    class BaseHTTPMiddleware {
        <<Starlette>>
    }
    Exception <|-- ApiError
    BaseHTTPMiddleware <|-- TrazadorMiddleware
    deps ..> security : leer_token
    deps --> Sesion
    Sesion --> Rol
    deps ..> ApiError : no_autenticado / sin_permiso
```

`editor = requiere_roles(AUROR, ADMIN)` protege el alta, la edición, la ubicación, los medios, la exportación CSV y el informe; `solo_admin = requiere_roles(ADMIN)` protege el borrado, la importación, la revisión, los logs y las rutas `/xml` de escritura y consulta.

---

## B.1.5 Diagrama de secuencia: editar una ficha (`PATCH /characters/{id}`)

```mermaid
sequenceDiagram
    actor C as Cliente
    participant M as TrazadorMiddleware
    participant R as routers/personajes
    participant D as deps.editor
    participant S as ServicioPersonajes
    participant P as PersonajesPostgres
    participant X as ServicioXml
    participant B as BaseXRest
    C->>M: PATCH + Bearer
    M->>R: petición con traza_id
    R->>D: sesion_actual()
    D-->>R: Sesion(rol AUROR)
    R->>S: actualizar(id, parche)
    S->>P: actualizar(id, cambios)
    P-->>S: Personaje
    S->>X: sincronizar(personaje)
    X->>B: fusionar_identidad(slug, nombre, casa, rol)
    S-->>R: Personaje
    R-->>M: 200 JSON camelCase
    M-->>C: respuesta + log JSON (estado, duración)
```

---

## B.1.6 Diagrama de estados: importación y revisión

```mermaid
stateDiagram-v2
    state "Importación" as I {
        [*] --> EN_CURSO : POST /import/potterdb
        EN_CURSO --> OK : todas las páginas procesadas
        EN_CURSO --> ERROR : fallo de PotterDB o de la BD
    }
    state "Campo dudoso (Pendiente)" as P {
        [*] --> PENDIENTE : normalizar() no puede decidir
        PENDIENTE --> ACEPTADO : resolver(normalizar)
        PENDIENTE --> DESCARTADO : resolver(no normalizar)
    }
```

---

[Volver al Anexo B](Anexo-B-Diagramas-UML) · [Volver al inicio](Home)
