# Reto 3 · CodeForge · Anuario Digital de Hogwarts

## Cómo está montado el proyecto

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

## Qué es

El **Anuario Digital de Hogwarts** es un sistema completo para construir, mantener y
consultar un anuario de personajes del universo de Harry Potter. Un **backend propio**
importa los datos de la API pública [PotterDB](https://potterdb.com/), los normaliza y
los guarda en varios formatos (PostgreSQL, XML en BaseX, CSV y un binario MessagePack).
Tres clientes los consultan y los editan:

| Cliente | Para qué sirve |
| --- | --- |
| **Escritorio JavaFX** | Puesto de trabajo del anuario: tabla con filtros, alta/edición/baja de fichas, importación desde PotterDB, revisión de datos dudosos, informes PDF y CSV, edición editorial del XML. |
| **App Android** | Captura en movilidad: autorretrato con la cámara, vídeo de hasta 60 s, lugar muggle por GPS y consulta sin conexión. |
| **Unity 3D** | Experiencia inmersiva: una sala de exposiciones en primera persona con retratos interactivos que muestran la ficha de la API, NPCs y un minijuego de hechizos. |

**Regla de oro:** ningún cliente habla con PostgreSQL, BaseX ni PotterDB. Todos pasan
por la API, que decide permisos, valida y elige dónde leer y escribir. Una foto subida
desde el móvil se ve al instante en el escritorio y en Unity.

Equipo: **Alain, Aitor y Koldo**.

## Índice de la wiki

| Página | Contenido |
| --- | --- |
| [[Arquitectura]] | Cómo está hecho: capas, recorrido del dato, formatos, roles, secuencias. |
| [[Modelo UML]] | Diagramas de clases, entidad-relación, componentes y despliegue. |
| [[Backend API]] | Qué hace la API, cómo funciona por dentro y **guía de uso** (arranque, endpoints, ejemplos). |
| [[Cliente Escritorio]] | JavaFX: estructura y **guía de uso** paso a paso. |
| [[App Android]] | Kotlin: estructura y **guía de uso** paso a paso. |
| [[Unity 3D]] | Sala 3D: scripts y **guía de uso** (controles, hechizos, minijuego). |
| [[Pruebas y CI]] | Tests, cobertura, análisis estático y GitHub Actions. |
| [[Puesta en marcha]] | Arranque rápido de todo el sistema en un equipo nuevo. |

## Tecnologías

| Parte | Stack |
| --- | --- |
| Backend | Python 3.12, FastAPI, Pydantic, psycopg, structlog, Argon2id, JWT HS256, ffmpeg/ffprobe, Docker Compose |
| Datos | PostgreSQL 16 (tipos compuestos, dominios, `INHERITS`, `TEXT[]`, `tsvector`), BaseX (XML + XQuery + XSD), MessagePack, CSV |
| Escritorio | Java 21, JavaFX 21, FXML/Scene Builder, Jackson, JasperReports, Maven (fat JAR con Shade), JUnit 5, JaCoCo |
| Android | Kotlin, Navigation Component, ViewModel, Retrofit/OkHttp, Paging 3, CameraX, EncryptedSharedPreferences, Detekt, JaCoCo |
| Unity | Unity 6.3 LTS (6000.3.24f1), C#, URP, Input System, UnityWebRequest, Newtonsoft.Json, TextMeshPro, Video Player |
| CI | GitHub Actions (backend + escritorio, cobertura mínima 80 %) |

## Organización del repositorio

| Ruta | Contenido |
| --- | --- |
| `backend/` | API FastAPI, SQL de PostgreSQL, XSD, Docker Compose y tests. |
| `desktop/` | Cliente JavaFX con Maven, informes `.jrxml` y tests. |
| `android/CodeForge/` | App Android en Kotlin, recursos y tests. |
| `unity/` | Proyecto Unity: escena, prefabs, scripts y recursos. |
| `docs/` | Notas de trabajo del equipo. |
| `.github/workflows/` | Pipeline de CI. |

**Ramas:** `main` (estable), `Develop` (integración) y `feature/backend`,
`feature/desktop`, `feature/android`, `feature/unity`, integradas por Pull Request.
