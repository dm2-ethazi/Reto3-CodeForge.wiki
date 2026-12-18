# Anexo B · Diagramas UML

Diagramas del sistema en Mermaid (GitHub los renderiza directamente).

## 1. Diagrama de despliegue

```mermaid
flowchart TB
    subgraph PC["Equipo servidor · Docker Compose (proyecto 'anuario')"]
        subgraph api["contenedor anuario-api :8000"]
            FA["FastAPI + uvicorn"]
            FF["ffmpeg / ffprobe"]
        end
        subgraph pg["contenedor anuario-postgres :5432"]
            PGS[("PostgreSQL 16<br/>volumen pgdata")]
        end
        subgraph bx["contenedor basex :1984 / REST 8080"]
            BXS[("BaseX<br/>volumen XML")]
        end
        VOL[("volumen datos<br/>medios · logs · exportaciones")]
        FA --> PGS
        FA --> BXS
        FA --> VOL
    end
    W["Windows / Linux<br/>anuario-desktop-*.jar"] -->|HTTPS| FA
    M["Android ≥ 8 (API 26)<br/>app-debug.apk"] -->|HTTPS| FA
    U["Windows<br/>build Unity"] -->|HTTPS| FA
    FA -->|HTTPS| PDB["api.potterdb.com"]
```

## 2. Modelo de dominio (backend · `app/modelos/dominio.py`)

```mermaid
classDiagram
    direction LR
    class Casa {
        <<enumeration>>
        GRYFFINDOR
        SLYTHERIN
        RAVENCLAW
        HUFFLEPUFF
        SIN_CASA
    }
    class Rol {
        <<enumeration>>
        VISITANTE
        AUROR
        ADMIN
    }
    class Personaje {
        +UUID id
        +str slug
        +str nombre
        +Casa casa
        +str rol
        +int anio_nacimiento
        +date fecha_nacimiento
        +str lugar_nacimiento
        +str pais_nacimiento
        +list~str~ alias
        +str especie
        +str genero
        +str linaje
        +str patronus
        +str animagus
        +UUID origen_id
        +datetime creado_en
        +datetime actualizado_en
        -bool eliminado
        -dict datos_origen
        -list~str~ campos_editados
    }
    class Varita {
        +str madera
        +str nucleo
        +float longitud_cm
    }
    class UbicacionMuggle {
        +float latitud
        +float longitud
        +str nombre_lugar
    }
    class Medios {
        +str retrato
        +str autorretrato
        +str video
    }
    class Editorial {
        +list~str~ biografia
        +list~str~ citas
        +list~str~ curiosidades
        +list~str~ etiquetas
        +str revision_usuario
        +datetime revision_fecha
    }
    class PersonajeResumen {
        +UUID id
        +str slug
        +str nombre
        +Casa casa
        +str rol
        +list~str~ alias
        +str retrato
    }
    class Pagina {
        +int total
        +int pagina
        +int tamano
        +int paginas
    }
    class PersonajeAlta
    class PersonajeParche
    class Usuario {
        +UUID id
        +str correo
        +Rol rol
        -str hash_clave
    }
    class TokenRespuesta {
        +str access_token
        +str token_type
        +int expires_in
        +Rol rol
    }
    class Pendiente {
        +UUID id
        +str campo
        +str valor_origen
        +str valor_propuesto
        +str motivo
        +list~str~ sugerencias
        +str estado
    }

    Personaje --> Casa
    Personaje "1" *-- "0..1" Varita
    Personaje "1" *-- "0..1" UbicacionMuggle
    Personaje "1" *-- "1" Medios
    Personaje "1" o-- "0..1" Editorial : BaseX
    Personaje "1" -- "0..*" Pendiente : revisión
    Pagina "1" o-- "*" PersonajeResumen
    PersonajeResumen ..> Personaje : resume
    PersonajeAlta ..> Personaje : crea
    PersonajeParche ..> Personaje : modifica
    Usuario --> Rol
    TokenRespuesta --> Rol
```

## 3. Modelo entidad-relación (PostgreSQL)

```mermaid
erDiagram
    USUARIO {
        uuid id PK
        varchar correo UK
        text hash_clave
        varchar rol "VISITANTE|AUROR|ADMIN"
        timestamptz creado_en
    }
    PERSONAJE {
        uuid id PK
        varchar slug UK
        varchar nombre
        casa_hogwarts casa "DOMAIN"
        varchar rol
        smallint anio_nacimiento "1000-2026"
        text_array alias "TEXT[]"
        tipo_varita varita "TYPE compuesto"
        tipo_ubicacion ubicacion_muggle "TYPE compuesto"
        jsonb datos_origen
        text_array campos_editados
        char64 retrato_sha FK
        char64 autorretrato_sha FK
        char64 video_sha FK
        boolean eliminado
        timestamptz actualizado_en "trigger"
    }
    PERSONAL_HOGWARTS {
        varchar cargo
        varchar departamento
    }
    MATERIAL {
        char64 sha256 PK
        varchar tipo "RETRATO|AUTORRETRATO|VIDEO"
        varchar mime
        bigint bytes
        smallint duracion_s "1-60"
        text ruta
    }
    REVISION_PENDIENTE {
        uuid id PK
        uuid personaje_id FK
        varchar campo
        text valor_origen
        text valor_propuesto
        varchar motivo
        text_array sugerencias
        varchar estado "PENDIENTE|ACEPTADO|DESCARTADO"
    }
    IMPORTACION {
        uuid id PK
        timestamptz iniciada_en
        integer registros
        integer descartados
        varchar estado "EN_CURSO|OK|ERROR"
    }
    PERSONAJE ||--o| MATERIAL : "retrato"
    PERSONAJE ||--o| MATERIAL : "autorretrato"
    PERSONAJE ||--o| MATERIAL : "video"
    PERSONAJE ||--o{ REVISION_PENDIENTE : "tiene"
    PERSONAL_HOGWARTS ||--|| PERSONAJE : "INHERITS"
```

Tipos objeto-relacionales (`sql/01_tipos.sql`):

| Tipo | Definición |
| --- | --- |
| `tipo_varita` | `(madera VARCHAR(40), nucleo VARCHAR(60), longitud_cm NUMERIC(4,1))` |
| `tipo_ubicacion` | `(latitud NUMERIC(9,6), longitud NUMERIC(9,6), nombre_lugar VARCHAR(100))` |
| `casa_hogwarts` | `DOMAIN VARCHAR(20) CHECK IN ('Gryffindor','Slytherin','Ravenclaw','Hufflepuff','Sin casa')` |

## 4. Clases del backend (servicios y repositorios)

```mermaid
classDiagram
    direction TB
    class Contenedor {
        construye repos y servicios al arrancar
    }
    class RepositorioPersonajes {
        <<interface>>
        +insertar(Personaje)
        +obtener(id)
        +obtener_por_slug(slug)
        +listar(filtro)
        +actualizar(id, cambios)
        +eliminar(id)
        +upsert_importado(p, forzar_origen)
        +asociar_medio(id, tipo, material)
        +guardar_ubicacion(id, ubicacion)
        +contar_por_casa()
    }
    class RepositorioUsuarios {
        <<interface>>
        +obtener_por_correo(correo)
        +crear(usuario)
        +hay_usuarios()
    }
    class RepositorioRevisiones {
        <<interface>>
        +guardar(pendiente)
        +listar()
        +pendientes_de(id)
        +resolver()
    }
    class RepositorioImportaciones {
        <<interface>>
        +crear()
        +actualizar()
        +en_curso()
    }
    class AlmacenXml {
        <<interface>>
        +crear_si_falta(slug, doc)
        +fusionar_identidad(slug, nombre, casa, rol)
        +guardar_editorial(slug, fragmento)
        +obtener(slug)
        +consulta(xquery)
    }
    class PersonajesPostgres
    class PersonajesMemoria
    class UsuariosPostgres
    class UsuariosMemoria
    class RevisionesPostgres
    class RevisionesMemoria
    class ImportacionesPostgres
    class ImportacionesMemoria
    class BaseXRest
    class XmlMemoria
    class AlmacenMedios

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

    class ServicioPersonajes
    class ServicioImportacion
    class ClientePotterDB
    class ServicioRevision
    class ServicioMedios
    class ServicioXml
    class ServicioCsv
    class ServicioCache

    Contenedor *-- ServicioPersonajes
    Contenedor *-- ServicioImportacion
    Contenedor *-- ServicioRevision
    Contenedor *-- ServicioMedios
    Contenedor *-- ServicioXml
    Contenedor *-- ServicioCsv
    Contenedor *-- ServicioCache

    ServicioPersonajes --> RepositorioPersonajes
    ServicioPersonajes --> ServicioXml
    ServicioImportacion --> ClientePotterDB
    ServicioImportacion --> RepositorioPersonajes
    ServicioImportacion --> RepositorioRevisiones
    ServicioImportacion --> RepositorioImportaciones
    ServicioImportacion --> ServicioXml
    ServicioRevision --> RepositorioRevisiones
    ServicioRevision --> RepositorioPersonajes
    ServicioMedios --> AlmacenMedios
    ServicioMedios --> RepositorioPersonajes
    ServicioXml --> AlmacenXml
    ServicioCsv --> RepositorioPersonajes
    ServicioCache --> RepositorioPersonajes
```

Routers (capa HTTP): `auth`, `casas`, `personajes`, `media`, `cache`, `export`,
`importacion`, `revision`, `xml`, `informes`, `logs`, `salud`.

## 5. Clases del cliente de escritorio (JavaFX)

```mermaid
classDiagram
    direction LR
    class AnuarioApp
    class Lanzador
    class Navegacion
    class Dialogos
    class ApiCliente {
        java.net.http + Jackson + Bearer
    }
    class SesionServicio
    class FichaServicio
    class DetalleListadoServicio
    class MediosServicio
    class InformeServicio {
        JasperReports
    }
    class CacheServicio {
        .anu + SHA-256
    }
    class EditorialServicio {
        If-Match / ETag
    }
    class LoginControlador
    class AnuarioControlador
    class FichaControlador
    class EditorFichaControlador
    class ImportarControlador
    class RevisionControlador
    class MediosControlador
    class UbicacionControlador
    class InformeControlador
    class CacheControlador
    class EditorialControlador
    class Personaje {
        <<record>>
    }
    class Sesion {
        <<record>>
    }
    class ErrorApi {
        <<record>>
    }

    Lanzador --> AnuarioApp
    AnuarioApp --> Navegacion
    Navegacion --> LoginControlador
    Navegacion --> AnuarioControlador
    AnuarioControlador --> Dialogos
    Dialogos --> EditorFichaControlador
    Dialogos --> ImportarControlador
    Dialogos --> RevisionControlador
    Dialogos --> MediosControlador
    Dialogos --> UbicacionControlador
    Dialogos --> InformeControlador
    Dialogos --> CacheControlador
    Dialogos --> EditorialControlador
    AnuarioControlador --> FichaControlador
    LoginControlador --> SesionServicio
    AnuarioControlador --> DetalleListadoServicio
    EditorFichaControlador --> FichaServicio
    MediosControlador --> MediosServicio
    InformeControlador --> InformeServicio
    CacheControlador --> CacheServicio
    EditorialControlador --> EditorialServicio
    SesionServicio --> ApiCliente
    FichaServicio --> ApiCliente
    DetalleListadoServicio --> ApiCliente
    MediosServicio --> ApiCliente
    InformeServicio --> ApiCliente
    CacheServicio --> ApiCliente
    EditorialServicio --> ApiCliente
    SesionServicio --> Sesion
    FichaServicio --> Personaje
    ApiCliente ..> ErrorApi : lanza
```

## 6. Clases de la app Android (MVVM)

```mermaid
classDiagram
    direction LR
    class AnuarioApplication {
        clientes, caché y eventos compartidos
    }
    class MainActivity
    class LoginFragment
    class LoginViewModel
    class YearbookFragment
    class YearbookViewModel
    class CharacterAdapter
    class DetailFragment
    class DetailViewModel
    class PhotoFragment
    class VideoFragment
    class MediaDraftViewModel
    class LocationFragment
    class LocationViewModel
    class SettingsFragment
    class SettingsViewModel
    class CharacterRepository
    class CharacterPagingSource
    class MediaRepository
    class Api {
        <<Retrofit>>
    }
    class AnuCache
    class AnuCodec
    class SessionStorage {
        EncryptedSharedPreferences
    }
    class MediaPolicy
    class StreamingFileBody
    class RequestController

    MainActivity --> LoginFragment
    MainActivity --> YearbookFragment
    MainActivity --> DetailFragment
    MainActivity --> PhotoFragment
    MainActivity --> VideoFragment
    MainActivity --> LocationFragment
    MainActivity --> SettingsFragment
    LoginFragment --> LoginViewModel
    YearbookFragment --> YearbookViewModel
    YearbookFragment --> CharacterAdapter
    DetailFragment --> DetailViewModel
    PhotoFragment --> MediaDraftViewModel
    VideoFragment --> MediaDraftViewModel
    LocationFragment --> LocationViewModel
    SettingsFragment --> SettingsViewModel
    LoginViewModel --> SessionStorage
    YearbookViewModel --> CharacterRepository
    DetailViewModel --> CharacterRepository
    LocationViewModel --> CharacterRepository
    MediaDraftViewModel --> MediaRepository
    SettingsViewModel --> SessionStorage
    CharacterRepository --> CharacterPagingSource
    CharacterRepository --> Api
    CharacterRepository --> AnuCache
    CharacterRepository --> RequestController
    AnuCache --> AnuCodec
    MediaRepository --> Api
    MediaRepository --> MediaPolicy
    MediaRepository --> StreamingFileBody
    AnuarioApplication --> CharacterRepository
    AnuarioApplication --> AnuCache
```

## 7. Clases de Unity (C#)

```mermaid
classDiagram
    direction LR
    class MonoBehaviour {
        <<Unity>>
    }
    class PlayerMovement {
        WASD · Shift · Space · ratón
    }
    class MovimientoBrazo
    class EfectoVarita
    class InteraccionCuadros {
        raycast + tecla E
    }
    class CuadroInteractuable
    class GestorIndicador
    class ApiAnuario {
        UnityWebRequest GET /characters
    }
    class InteraccionNPCs {
        E hablar · N avanzar
    }
    class NPCInteractuable
    class HUDHechizos
    class HechizoAccio {
        tecla F · cooldown 3 s
    }
    class HechizoRevelio {
        tecla R · cooldown 5 s
    }
    class HechizoLumos {
        tecla L · on/off
    }
    class OndaRevelio
    class PinturaRobada
    class FlotarPintura
    class MensajeRecuperacion
    class GestorMusica
    class MenuJuego {
        inicio · pausa ESC · confirmación
    }
    class OptimizadorEscena {
        60 FPS · sombras · URP
    }

    MonoBehaviour <|-- PlayerMovement
    MonoBehaviour <|-- InteraccionCuadros
    MonoBehaviour <|-- ApiAnuario
    MonoBehaviour <|-- HechizoAccio
    MonoBehaviour <|-- HechizoRevelio
    MonoBehaviour <|-- HechizoLumos
    MonoBehaviour <|-- MenuJuego
    MonoBehaviour <|-- OptimizadorEscena

    InteraccionCuadros --> CuadroInteractuable : detecta
    InteraccionCuadros --> GestorIndicador
    InteraccionCuadros --> ApiAnuario : pide ficha
    InteraccionNPCs --> NPCInteractuable
    HUDHechizos --> HechizoAccio
    HUDHechizos --> HechizoRevelio
    HUDHechizos --> HechizoLumos
    HechizoRevelio --> OndaRevelio
    HechizoRevelio --> PinturaRobada : revela aura
    HechizoAccio --> PinturaRobada : atrae
    PinturaRobada --> FlotarPintura
    PinturaRobada --> CuadroInteractuable : vuelve al original
    PinturaRobada --> MensajeRecuperacion
    PlayerMovement --> MovimientoBrazo
    MovimientoBrazo --> EfectoVarita
    MenuJuego --> PlayerMovement : congela
```

## 8. Casos de uso

```mermaid
flowchart LR
    V((Visitante))
    A((Auror))
    AD((Admin))
    subgraph Anuario
        UC1[Consultar catálogo y fichas]
        UC2[Descargar caché .anu]
        UC3[Recorrer la sala 3D]
        UC4[Crear / editar ficha]
        UC5[Subir autorretrato y vídeo]
        UC6[Guardar lugar muggle GPS]
        UC7[Exportar CSV / informe PDF]
        UC8[Borrar ficha]
        UC9[Importar de PotterDB]
        UC10[Revisar datos dudosos]
        UC11[Editar XML editorial / XQuery]
        UC12[Consultar logs]
    end
    V --> UC1 & UC2 & UC3
    A --> UC4 & UC5 & UC6 & UC7
    AD --> UC8 & UC9 & UC10 & UC11 & UC12
    A -. hereda .-> V
    AD -. hereda .-> A
```

## 9. Diagramas del contrato

Versiones en imagen entregadas con el contrato técnico:

| Casos de uso | Despliegue |
|---|---|
| ![Casos de uso](img/03-casos-uso.png) | ![Despliegue](img/02-despliegue.png) |

| Clases del dominio | Modelo PostgreSQL |
|---|---|
| ![Clases del dominio](img/04-clases-dominio.png) | ![Modelo PostgreSQL](img/05-modelo-postgresql.png) |

---

## Siguiente paso

- [Volver al inicio](Home)
