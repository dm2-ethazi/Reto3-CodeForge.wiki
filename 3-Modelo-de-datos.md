# 3 · Modelo de datos

El modelo gira en torno al **personaje**. Sus hechos viven en PostgreSQL; su parte narrativa, en un documento XML de BaseX; sus imágenes y vídeos, en disco con la huella en la base.

---

## 3.1 Entidades principales

| Entidad | Dónde | Qué representa | Campos clave |
|---|---|---|---|
| **Personaje** | PostgreSQL `personaje` | Una ficha del anuario | `id` (UUID), `slug` único, `nombre`, `casa`, `rol`, nacimiento (año, fecha, lugar, país), `alias[]`, `varita`, `ubicacion_muggle`, perfil (especie, género, linaje, patronus, animago), `eliminado` |
| **Personal de Hogwarts** | PostgreSQL `personal_hogwarts` | Personaje que además trabaja en el colegio | Hereda todo de `personaje` (`INHERITS`) y añade `cargo` y `departamento` |
| **Varita** | Tipo compuesto `tipo_varita` | Valor dentro de la ficha, no tabla aparte | `madera`, `nucleo`, `longitud_cm` |
| **Ubicación muggle** | Tipo compuesto `tipo_ubicacion` | Lugar favorito enviado por GPS desde Android | `latitud`, `longitud`, `nombre_lugar` |
| **Material** | PostgreSQL `material` | Un fichero multimedia | `sha256` (clave), `tipo` (RETRATO, AUTORRETRATO, VIDEO), `mime`, `bytes`, `duracion_s`, `ruta` |
| **Ficha editorial** | BaseX, un documento por personaje | La parte narrativa | atributos `slug`, `casa`, `rol` e `identidad/nombre` (espejo de solo lectura) y `editorial` (biografía, citas, curiosidades, etiquetas, `revision`) |
| **Revisión pendiente** | PostgreSQL `revision_pendiente` | Un valor dudoso de PotterDB que decide una persona | `campo`, `valor_origen`, `valor_propuesto`, `motivo`, `sugerencias[]`, `estado` |
| **Usuario** | PostgreSQL `usuario` | Cuenta que inicia sesión | `correo` único, `hash_clave` (Argon2id), `rol` |
| **Importación** | PostgreSQL `importacion` | Registro de cada volcado desde PotterDB | `iniciada_en`, `registros`, `descartados`, `estado` |

---

## 3.2 Relación entre ellas

| Relación | Cardinalidad | Cómo se implementa |
|---|---|---|
| Personaje → Material (retrato, autorretrato, vídeo) | 1 → 0..1 de cada tipo | Tres claves ajenas `retrato_sha`, `autorretrato_sha`, `video_sha` → `material.sha256` |
| Personaje → Varita / Ubicación | 1 → 0..1 | Columna de tipo compuesto dentro de `personaje` |
| Personaje → Revisión pendiente | 1 → 0..N | `revision_pendiente.personaje_id` con `ON DELETE CASCADE`; única por (personaje, campo, valor de origen) |
| Personaje → Ficha editorial | 1 → 0..1 | Por `slug`: el documento XML usa el mismo slug que la fila |
| Personal de Hogwarts → Personaje | Especialización | `INHERITS (personaje)` |
| Usuario → Rol | N → 1 | Columna `rol` con `CHECK` (VISITANTE, AUROR, ADMIN) |
| Material compartido | N fichas → 1 fichero | El mismo fichero (mismo SHA-256) se guarda una vez |

### Diagrama entidad-relación (PostgreSQL)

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

### Diagrama de clases del dominio (backend)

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

### Estructura de la ficha editorial (XML validado con `anuario.xsd`)

```xml
<!-- slug, casa, rol e identidad: espejo de PostgreSQL, solo lo escribe la sincronización -->
<personaje slug="albus-dumbledore" casa="Gryffindor" rol="Director">
  <identidad>
    <nombre>Albus Dumbledore</nombre>
  </identidad>
  <editorial>               <!-- lo edita ADMIN con PUT /xml/characters/{slug} -->
    <biografia><parrafo>Nació en Mould-on-the-Wold…</parrafo></biografia>
    <citas><cita>La felicidad se puede hallar…</cita></citas>
    <curiosidades><curiosidad>Colecciona patrones de calcetines.</curiosidad></curiosidades>
    <etiquetas><etiqueta>director</etiqueta></etiquetas>
    <revision usuario="admin@anuario.local" fecha="…"/>
  </editorial>
</personaje>
```

---

## 3.3 Qué datos se almacenan y cuáles se calculan

### Se almacenan

| Dato | Dónde | Origen |
|---|---|---|
| Hechos de la ficha (nombre, casa, rol, alias, varita, perfil, nacimiento) | `personaje` | PotterDB normalizado o edición manual |
| JSON original de PotterDB | `personaje.datos_origen` (JSONB) | Importación (procedencia y auditoría) |
| Qué campos se editaron a mano | `personaje.campos_editados` (TEXT[]) | Cada `PATCH` |
| Ubicación muggle | `personaje.ubicacion_muggle` | Android (GPS) o escritorio |
| Biografía, citas, curiosidades, etiquetas | BaseX | Edición editorial (ADMIN) |
| Imágenes y vídeos | `datos/medios/<sha256>` | Subidas y retratos de PotterDB |
| Metadatos del fichero | `material` | Al subir |
| Cuentas y hash de la contraseña | `usuario` | Siembra al arrancar |
| Valores dudosos y la decisión tomada | `revision_pendiente` | Importación + revisión |

### Se calculan

| Dato | Cuándo | Cómo |
|---|---|---|
| `slug` | Al crear | Derivado del nombre (`slugify`) si no se envía |
| Año, fecha, lugar y país de nacimiento | Al importar (y se guardan) | Extraídos del texto `born` de PotterDB; lo ambiguo va a revisión |
| Casa y especie canónicas | Al importar | Normalizador: traducción y lista cerrada |
| `actualizado_en` | En cada `UPDATE` | *Trigger* `tocar_actualizado` en PostgreSQL |
| `sha256`, `mime`, `duracion_s` | Al subir un medio | Huella del contenido, tipo real y `ffprobe` |
| Póster del vídeo y miniaturas | Al subir | `ffmpeg` / redimensionado |
| Espejo de identidad del XML | Tras cada alta, edición o importación | Fusión con XQuery Update desde PostgreSQL |
| Paginación (`total`, `paginas`) | En cada listado | Consulta con `COUNT` y `LIMIT/OFFSET` |
| Recuentos por casa | `GET /casas`, informes | Agregado sobre las fichas activas |
| Informe del anuario | `GET /informes/anuario` | `total`, `porCasa`, `porRol`, `conRetrato`, `conAutorretrato`, `conVideo`, `conUbicacionMuggle`, `conVarita` |
| CSV | `GET /export/csv` | Generado a petición desde PostgreSQL |
| Sobre `.anu` y su `sha256` | `GET /cache/anu` | MessagePack generado desde PostgreSQL; la huella va dentro y en el `ETag` |
| `ETag` del XML | Al leer o guardar | Huella del documento, para detectar conflictos con `If-Match` |
| Token JWT | Al iniciar sesión | Firmado con el secreto; **no** se guarda |
| Retrato que se muestra | En los clientes | El autorretrato gana al retrato importado |

---

## Siguiente

- [4 · Backend](4-Backend)

[Volver al inicio](Home)
