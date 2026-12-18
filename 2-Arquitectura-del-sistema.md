# 2 · Arquitectura del sistema

El sistema sigue una arquitectura **cliente-servidor con un único backend**. El backend es el núcleo con toda la lógica y el acceso a datos; los tres clientes son «caras» distintas del mismo anuario.

---

## 2.1 Esquema general

```mermaid
flowchart LR
    subgraph Clientes
        JFX["🖥️ Escritorio JavaFX 21<br/>CRUD · informes PDF · CSV · editorial"]
        AND["📱 App Android (Kotlin)<br/>foto · vídeo · GPS · sin conexión"]
        UNI["🏰 Unity 6.3 (C#)<br/>sala 3D · retratos · hechizos"]
    end

    subgraph Backend["⚙️ Backend FastAPI · /api/v1 (Docker)"]
        API["routers/<br/>contrato HTTP + roles JWT"]
        SRV["servicios/<br/>normalización · validación · reglas"]
        REP["repos/<br/>SQL · XQuery · ficheros"]
        API --> SRV --> REP
    end

    POTTER[("🌐 PotterDB<br/>API pública JSON")]
    PG[("🐘 PostgreSQL 16<br/>objeto-relacional<br/>fuente de verdad")]
    BX[("📄 BaseX<br/>XML nativo<br/>ficha editorial")]
    FS[("💾 Disco<br/>imágenes · vídeos<br/>CSV · .anu · logs")]

    JFX -- "HTTP + JWT" --> API
    AND -- "HTTP + JWT" --> API
    UNI -- "HTTP (lectura)" --> API

    SRV -- "importación bajo demanda" --> POTTER
    REP --> PG
    REP --> BX
    REP --> FS

    API -. "caché .anu (MessagePack)" .-> JFX
    API -. "caché .anu" .-> AND
```

**Despliegue:** los tres servicios del servidor (API, PostgreSQL y BaseX) se levantan con un único `docker compose up` y guardan sus datos en volúmenes (`pgdata`, `basexdata`, `datos`). La instancia de la demo corre en un servidor propio y se publica por HTTPS con Tailscale. Diagrama de despliegue en el [Anexo B](Anexo-B-Diagramas-UML#1-diagrama-de-despliegue).

---

## 2.2 Explicación de cada parte

| Parte | Tecnología | Responsabilidad | Lo que **no** hace |
|---|---|---|---|
| **API (backend)** | Python 3.12, FastAPI, Pydantic, structlog | Único punto de entrada: autentica, aplica roles, valida, normaliza, decide dónde leer y escribir, genera CSV, `.anu` e informes | No guarda sesiones (JWT sin estado) |
| **PostgreSQL 16** | Objeto-relacional | **Fuente de verdad** de los hechos: fichas, medios (por huella), usuarios, revisiones, importaciones | No guarda el texto narrativo |
| **BaseX** | Base XML nativa, XQuery, XSD | **Ficha editorial**: biografía, citas, curiosidades, etiquetas, con un espejo de identidad de solo lectura | No es fuente de los hechos |
| **Almacén de medios** | Disco (`datos/medios`) + ffmpeg | Binarios nombrados por SHA-256, pósteres y miniaturas, servidos con `ETag` y `Range` | — |
| **PotterDB** | API pública externa | **Origen** de los datos, consultado solo al importar | No se consulta al leer |
| **Escritorio** | Java 21, JavaFX, JasperReports | Gestión completa del anuario e informes PDF compuestos en el cliente | No habla con ninguna base de datos |
| **Android** | Kotlin, MVVM, Retrofit, CameraX | Captura de medios y GPS, consulta offline | No encola escrituras sin red |
| **Unity** | C#, URP, UnityWebRequest | Exposición 3D que lee las fichas de la API | No escribe |
| **CI** | GitHub Actions | Pruebas y cobertura ≥ 80 % en cada push y PR | — |

---

## 2.3 Justificación de las decisiones técnicas

| Decisión | Por qué | Alternativas descartadas |
|---|---|---|
| **Una sola API** como puerta de todos los clientes | Las reglas (roles, validación, precedencia de lo editado) viven en un solo sitio; un dato capturado en un cliente se ve al instante en los otros | Que cada cliente hable con la base: reglas triplicadas y credenciales de BD en los clientes |
| **FastAPI + Pydantic** | Validación declarativa de cada campo, OpenAPI/Swagger automático (contrato vivo para los tres clientes) y tipado con mypy | Frameworks sin contrato generado, que obligan a documentar a mano |
| **Cada dato tiene un solo dueño**: hechos en PostgreSQL, narrativa en BaseX | Tras el feedback del cliente: guardar el mismo personaje en dos bases obliga a decidir qué copia manda. Cada motor hace lo que mejor sabe: integridad y búsqueda en el relacional; jerarquía, XSD y XQuery en el documental | Duplicar el catálogo en las dos bases (v1.0 del contrato); solo PostgreSQL con XML generado al vuelo (incumple «base XML nativa»); solo BaseX (deja sin uso lo objeto-relacional) |
| **Mecanismos objeto-relacionales** (tipos compuestos, dominio, `TEXT[]`, herencia) | Lo pide el pliego y además la propia base valida el dato aunque llegue de otro cliente | Tablas auxiliares para varita, ubicación y alias |
| **PotterDB como origen, no como dependencia en caliente** | Limita peticiones y tiene más de 5.000 páginas; el anuario aporta datos que el origen no tiene; un catálogo estable se puede demostrar y auditar | Consultar PotterDB en cada lectura (latencia y dependencia de un tercero) |
| **Precedencia por campo** (`campos_editados`) | Reimportar actualiza sin pisar el trabajo hecho a mano | Sobrescribir todo; versionar cada ficha (más coste) |
| **Revisión humana** de los datos dudosos | Bloquear la importación deja fichas fuera; un valor por defecto las corrompe | Rechazar la ficha; adivinar el valor |
| **`.anu` como sobre MessagePack estándar** con SHA-256 | Formato binario compacto y legible desde Java, Kotlin y Python; la huella detecta copias corruptas | Serialización nativa de Java (`ObjectOutputStream`): solo la entiende Java y es frágil entre versiones |
| **JWT HS256 sin estado** con el rol dentro | La API no guarda sesiones y escala sin almacén compartido; cada cliente envía su `Bearer` | Sesiones en servidor |
| **Repositorios como `Protocol`** con versión PostgreSQL/BaseX y versión en memoria | Las pruebas corren sin bases de datos (rápidas y en CI) y la API arranca en modo demo sin Docker | Probar solo contra bases reales |
| **Medios en disco por hash** y solo la huella en la base | La base no crece con binarios; el mismo fichero no ocupa dos veces; servir con `Range` permite reproducir vídeo sin descargarlo entero | Guardar binarios en la base (`bytea`) |
| **Docker Compose** | Cualquier equipo levanta API + PostgreSQL + BaseX con una orden y los mismos datos de esquema | Instalación manual de cada servicio |
| **Fat JAR** en escritorio | Un solo archivo con JavaFX y sus nativos: basta el JDK 21 | Instalador por sistema; exigir JavaFX instalado |
| **MVVM** en Android | Separa pantallas de estado y datos; sobrevive a rotaciones y facilita las pruebas | Lógica en las Activities |
| **Unity de solo lectura** | La sala es para visitantes; la edición ya está cubierta por escritorio y móvil | Editar desde la escena 3D |

Más detalle en [5 · Persistencia de datos](5-Persistencia-de-datos#53-justificación-del-diseño).

---

## 2.4 Cómo funciona por dentro

### 2.4.1 Capas del backend

```mermaid
flowchart LR
    C[Clientes<br/>JavaFX · Unity · Android] -->|HTTP JSON + JWT| M[Middleware<br/>traza y log]
    M --> R[routers/<br/>validan y serializan]
    R --> S[servicios/<br/>reglas de negocio]
    S --> P[repos/<br/>acceso a datos]
    P --> PG[(PostgreSQL<br/>hechos)]
    P --> BX[(BaseX<br/>editorial XML)]
    P --> FS[(datos/medios<br/>binarios)]
    S --> API[PotterDB]
```

- **routers/** — reciben la petición, Pydantic valida, una dependencia comprueba el rol
  (`editor`, `solo_admin`) y llaman a un servicio. Sin SQL ni reglas.
- **servicios/** — normalización, precedencia de lo editado a mano, validación de medios,
  sincronización con el XML, CSV y sobre binario.
- **repos/** — cada repositorio cumple un `Protocol` (`repos/base.py`) con dos
  implementaciones: **PostgreSQL/BaseX** (despliegue) y **memoria** (pruebas).
- **contenedor.py** — construye todo al arrancar. Sin `ANUARIO_DATABASE_URL` usa memoria;
  sin `ANUARIO_BASEX_URL` usa XML en memoria. Servicios y routers no saben qué hay detrás.

Las dependencias van en un solo sentido: `routers → servicios → repos`.

### 2.4.2 Capas de los clientes

| Cliente | Patrón | Capas |
| --- | --- | --- |
| Escritorio | MVC con FXML | `AnuarioApp → Navegacion → controlador/ → servicio/ → ApiCliente → API` y `modelo/` (records) |
| Android | MVVM (una Activity + Fragments) | `ui/<pantalla>/Fragment + ViewModel → data/repository → data/remote (Retrofit)` y `data/cache` |
| Unity | Componentes `MonoBehaviour` | `Player/`, `Cuadros/`, `minijuego/`, `Menu/`, `Rendimiento/` y `Api/ApiAnuario` |

### 2.4.3 Recorrido del dato (cinco formatos)

```mermaid
flowchart TB
    J["1 · JSON PotterDB<br/>(origen)"] -->|normalizador.py| N["Normalización<br/>HTML, NFC, casa, especie,<br/>año, varita"]
    N -->|dudas| RV[("revision_pendiente")]
    N -->|UPSERT por slug<br/>respeta campos_editados| PG[("2 · PostgreSQL<br/>fuente de verdad")]
    PG -->|fusiona identidad<br/>XQuery Update| BX[("3 · XML BaseX<br/>ficha editorial · XSD")]
    PG -->|GET /export/csv| CSV["4 · CSV<br/>intercambio"]
    PG -->|GET /cache/anu| ANU["5 · .anu MessagePack<br/>+ SHA-256 · caché offline"]
    MED["Medios subidos"] -->|SHA-256, ffprobe ≤ 60 s| FS[("datos/medios")]
    FS -. huella .-> PG
```

1. **JSON (origen):** si se pide una ficha que no está, el backend la busca en PotterDB y la
   normaliza (espacios, casas, alias repetidos, año de nacimiento, vacíos → `NULL`).
2. **PostgreSQL:** guarda los hechos con mecanismos objeto-relacionales (`tipo_ubicacion`,
   `tipo_varita`, dominio `casa_hogwarts`, `TEXT[]` con índice GIN e `INHERITS`).
3. **XML en BaseX:** biografía, citas, curiosidades y etiquetas; un documento por personaje
   validado con `anuario.xsd`.
4. **CSV:** exportación/importación, una fila por personaje.
5. **`.anu`:** sobre MessagePack con `version`, `generadoEn`, `total`, `personajes` y `sha256`.
   Caché de lectura regenerable, **no** es copia de seguridad.
6. **Medios:** imágenes y vídeos (≤ 60 s) validados por su contenido real y guardados por hash.

### 2.4.4 Roles

| Rol | Puede |
| --- | --- |
| `VISITANTE` | Leer catálogo, casas, XML, medios y caché. |
| `AUROR` | + alta y edición, autorretrato, vídeo, ubicación, CSV e informes. |
| `ADMIN` | + baja lógica, importación PotterDB, revisión, edición editorial XML, XQuery y `GET /logs`. |

El rol viaja dentro del JWT (HS256, 30 min). La API no guarda sesiones.

### 2.4.5 Secuencia: login y consulta de una ficha

```mermaid
sequenceDiagram
    actor U as Usuario
    participant C as Cliente
    participant MW as TrazadorMiddleware
    participant R as Router
    participant S as Servicio
    participant DB as PostgreSQL
    U->>C: correo + clave
    C->>R: POST /auth/token
    R->>S: verificar (Argon2id)
    S->>DB: usuario por correo
    R-->>C: access_token (JWT con rol)
    C->>MW: GET /characters/{id} + Bearer
    MW->>R: asigna X-Request-Id
    R->>S: obtener ficha
    S->>DB: SELECT personaje
    S-->>R: Personaje
    R-->>C: 200 JSON + X-Request-Id
```

### 2.4.6 Secuencia: importar desde PotterDB

```mermaid
sequenceDiagram
    actor A as ADMIN (escritorio)
    participant API as POST /import/potterdb
    participant I as ServicioImportacion
    participant P as PotterDB
    participant N as normalizador
    participant PG as PostgreSQL
    participant BX as BaseX
    A->>API: {slug} o {busqueda, casa, maximo}
    API->>I: importar
    I->>P: GET characters (reintentos ante 429/5xx)
    P-->>I: JSON
    alt varias coincidencias
        I-->>A: candidatos (no guarda nada)
    else una ficha
        I->>N: normalizar
        N-->>I: Personaje + pendientes
        I->>PG: UPSERT por slug (sin pisar campos_editados)
        I->>PG: INSERT revision_pendiente
        I->>BX: crear_si_falta + fusionar_identidad
        I-->>A: {importados, actualizados, conservados, pendientes, personajeId}
    end
```

### 2.4.7 Secuencia: subir un vídeo desde Android

```mermaid
sequenceDiagram
    actor U as AUROR (móvil)
    participant A as App Android
    participant API as POST /characters/{id}/video
    participant M as ServicioMedios
    participant FS as datos/medios
    participant PG as PostgreSQL
    U->>A: graba ≤ 60 s (CameraX)
    A->>A: MediaPolicy (MP4, ≤ 80 MB, ≤ 60 s)
    A->>API: multipart en streaming
    API->>M: validar tipo real
    M->>M: ffprobe (duración) + ffmpeg (póster)
    M->>FS: guardar como <sha256>
    M->>PG: material + video_sha
    API-->>A: ficha actualizada
    Note over A,PG: El escritorio y Unity ya lo ven
```

### 2.4.8 Errores y trazabilidad

- Todos los errores salen como `{codigo, mensaje, traza_id, detalles?}`, nunca con traza técnica.
- Cada respuesta lleva `X-Request-Id`, el mismo id que aparece en los logs JSON.
- Logs: structlog en JSON por consola y `datos/logs/backend.log` (rotación diaria, 30 días,
  credenciales enmascaradas). Android escribe `files/logs/codeforge.log` (512 KiB + rotación).


## 2.5 Diagramas del contrato

| Arquitectura general | Recorrido del dato |
|---|---|
| ![Arquitectura general](img/01-arquitectura-general.png) | ![Flujo del dato](img/09-flujo-dato.png) |

| Secuencia de ingesta desde PotterDB |
|---|
| ![Secuencia de ingesta](img/06-secuencia-ingesta.png) |

Paleta común de los tres clientes:

![Paleta del contrato](img/11-paleta.png)

---

## Siguiente

- [3 · Modelo de datos](3-Modelo-de-datos)

[Volver al inicio](Home)
