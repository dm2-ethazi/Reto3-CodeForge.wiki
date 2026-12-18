# 4 · Backend

API REST en **Python 3.12 + FastAPI**, carpeta `backend/`. Es el único componente con lógica de negocio y acceso a datos. Referencia completa con ejemplos de cada ruta: [7.1 · Uso de la API](7.1-Uso-API).

---

## 4.1 Descripción de la API (endpoints principales)

Base `/api/v1`. JSON en camelCase. Autenticación con `Authorization: Bearer <JWT>`. Documentación viva en `/docs` (Swagger), `/redoc` y `/openapi.json`.

| Grupo | Método y ruta | Rol | Para qué |
|---|---|---|---|
| Salud | `GET /health` (fuera de `/api/v1`) | público | Estado de la API y de PostgreSQL, BaseX y ffprobe |
| Sesión | `POST /auth/token` · `GET /auth/yo` | público · autenticado | Iniciar sesión (JWT de 30 min) y ver la cuenta actual |
| Catálogo | `GET /characters?q&casa&rol&orden&page&tamano` | público | Listado paginado con búsqueda y filtros |
| | `GET /characters/{id}` | público | Ficha completa con medios y editorial |
| | `POST /characters` · `PATCH /characters/{id}` | AUROR, ADMIN | Alta y edición parcial |
| | `DELETE /characters/{id}` | ADMIN | Baja lógica |
| | `GET /casas` | público | Casas con su recuento |
| Medios | `POST /characters/{id}/imagen` · `/video` | AUROR, ADMIN | Subir autorretrato o vídeo |
| | `PUT /characters/{id}/ubicacion` | AUROR, ADMIN | Guardar el lugar muggle |
| | `GET /media/{sha256}` · `/miniatura` | público | Servir el fichero (`ETag`, `304`, `Range`) |
| Importación | `POST /import/potterdb` · `POST /import/csv` | ADMIN | Traer fichas de PotterDB o de un CSV |
| Revisión | `GET /reviews` · `PATCH /reviews/{id}` | ADMIN | Decidir los valores dudosos |
| XML | `GET /xml/characters/{slug}` | público | Ficha editorial |
| | `PUT /xml/characters/{slug}` · `POST /xml/reindexar` · `/xml/validar` · `/xml/consulta` | ADMIN | Editar, sincronizar, validar y consultar con XQuery |
| Intercambio | `GET /export/csv` | AUROR, ADMIN | Catálogo en CSV |
| | `GET /cache/anu` · `/cache/anu/estado` | público | Sobre MessagePack para consulta sin conexión |
| Métricas | `GET /informes/anuario` | AUROR, ADMIN | Totales para el informe PDF |
| Logs | `GET /logs?limite=1..200` | ADMIN | Últimas líneas del log |

---

## 4.2 Flujo de funcionamiento

### Arranque

```mermaid
flowchart TB
    A[crear_aplicacion] --> B[Configura logs JSON]
    B --> C[Contenedor: PostgreSQL/BaseX<br/>o memoria según variables]
    C --> D[Crea carpetas de datos]
    D --> E[Aplica migraciones pendientes<br/>sql/migraciones → schema_version]
    E --> F[Siembra cuentas ADMIN y AUROR<br/>si no hay usuarios]
    F --> G[Espera a BaseX hasta 40 s<br/>y crea los documentos que falten]
    G --> H[Lista para recibir peticiones]
```

### Una petición

```mermaid
sequenceDiagram
    participant C as Cliente
    participant M as TrazadorMiddleware
    participant D as Dependencias (JWT y rol)
    participant R as Router
    participant S as Servicio
    participant P as Repositorio
    C->>M: HTTP + Bearer
    M->>M: asigna X-Request-Id (o reutiliza el del cliente)
    M->>D: ruta protegida
    D->>D: valida JWT HS256 y comprueba el rol
    D-->>C: 401 / 403 si no vale
    D->>R: sesión válida
    R->>R: Pydantic valida cuerpo y parámetros (422)
    R->>S: llama al caso de uso
    S->>P: lee / escribe (PostgreSQL, BaseX, disco)
    S-->>R: resultado o ApiError
    R-->>M: respuesta JSON
    M->>M: log: método, ruta, estado, ms, rol
    M-->>C: respuesta + X-Request-Id
```

Las dependencias van en un solo sentido: `routers → servicios → repos`. Ningún router escribe SQL y ningún repositorio decide reglas.

### Importación desde PotterDB

1. `ClientePotterDB` pide la ficha por slug o la búsqueda (máximo 20), con reintentos y espera creciente solo ante `429` o `5xx`.
2. `normalizador.py` limpia HTML y espacios, pasa a Unicode NFC, traduce casa y especie, extrae el nacimiento, convierte la varita en tipo compuesto y manda lo dudoso a `revision_pendiente`.
3. **UPSERT** por slug: si el origen no cambió se reutiliza; si cambió, se actualizan solo los campos que **no** están en `campos_editados` (salvo `forzarOrigen`).
4. Se crea el documento XML si falta y se fusiona su identidad; la editorial no se toca.
5. Si la ficha trae imagen, se descarga como retrato (JPEG de 1080 px con miniatura) sin pisar uno existente.
6. Se guarda una instantánea MessagePack en `datos/instantaneas`.

Diagramas de secuencia completos: [2 · Arquitectura](2-Arquitectura-del-sistema#246-secuencia-importar-desde-potterdb).

---

## 4.3 Validaciones realizadas

| Capa | Qué valida | Error |
|---|---|---|
| **Autenticación** | Token presente, firma HS256 correcta y no caducado | `401 NO_AUTENTICADO` |
| **Autorización** | El rol del token permite la operación (`editor` = AUROR/ADMIN, `solo_admin`) | `403 SIN_PERMISO` |
| **Esquema (Pydantic)** | Tipos y límites de cada campo: nombre 1–120, slug ≤ 80, rol ≤ 40, año 1000–2026, latitud −90…90, longitud −180…180, nombre del lugar 1–100, varita 0–50 cm, `tamano` 1–100, `maximo` 1–20 | `422 VALIDACION` con `detalles` por campo |
| **Dominio** | Casa en la lista cerrada (`Casa` en Python y dominio `casa_hogwarts` en la base); rol de cuenta con `CHECK` | `422` / error de base |
| **Normalización de PotterDB** | Casa y rol conocidos, un solo año, rangos, longitudes máximas, formato de la varita y del UUID de origen | No bloquea: valor seguro + `revision_pendiente` |
| **Revisión** | El valor aceptado pasa las mismas reglas que una edición; un pendiente ya resuelto no se vuelve a decidir | `422` · `409 REVISION_YA_RESUELTA` |
| **Medios** | Tipo **real** por contenido (no por extensión): JPEG, PNG o WebP ≤ 5 MB; MP4 ≤ 80 MB y ≤ 60 s medido con `ffprobe` | `415 MEDIO_NO_VALIDO` · `413 MEDIO_DEMASIADO_GRANDE` |
| **XML editorial** | Documento válido contra `xsd/anuario.xsd` antes de entrar en BaseX | `422 XML_INVALIDO` |
| **Concurrencia** | `If-Match` contra el `ETag` actual del documento | `409 CONFLICTO_EDICION` |
| **Base de datos** | `CHECK`, `UNIQUE`, claves ajenas y casts explícitos a tipos compuestos (`%s::tipo_ubicacion`): valida aunque el dato llegue por otro camino | Error controlado |
| **Textos** | Alias recortados, sin espacios repetidos y sin duplicados; slug derivado y saneado | — |

Todos los errores salen con la misma forma `{"codigo", "mensaje", "traza_id", "detalles?"}`, nunca con una traza técnica. Tabla completa: [7.1 · Tabla de errores](7.1-Uso-API#10-tabla-de-errores).

---

## 4.4 Cómo se gestionan los eventos y las métricas

### Eventos (logs estructurados)

Cada evento es **una línea JSON** (structlog) con fecha UTC, nivel, nombre del evento y su `traza_id`. Se escribe por la salida estándar y en `datos/logs/backend.log`, que **rota cada noche y guarda 30 días**.

| Evento | Cuándo | Datos |
|---|---|---|
| Petición HTTP | Cada petición (middleware) | método, ruta, estado, **milisegundos**, rol |
| `login_correcto` / `login_fallido` | Inicio de sesión | correo, rol |
| `personaje_creado` / `_actualizado` / `_eliminado` | CRUD | slug, casa, campos cambiados |
| `medio_guardado` / `medio_eliminado` / `poster_no_generado` | Medios | tipo, sha256, bytes, duración |
| `retrato_guardado` | Retrato de PotterDB | slug, sha256 |
| `registro_descartado`, `xml_no_sincronizado`, `instantanea_guardada` | Importación | motivo, slug, fichero |
| `csv_exportado` / `csv_importado` | CSV | registros |
| `cache_generada` | Sobre `.anu` | total, sha256 |
| `migracion_aplicada`, `usuario_sembrado`, `xml_sincronizado`, `basex_no_disponible`, `parada` | Arranque y parada | versión, total |
| `jwt_secreto_por_defecto` | Arranque con el secreto de desarrollo | **Aviso** para cambiarlo |
| Error inesperado | Manejador global | traza técnica **solo en el log**, nunca en la respuesta |

- **Trazabilidad:** el mismo `X-Request-Id` aparece en la respuesta y en todas las líneas de esa petición. Un cliente que reporta un error da ese id y se encuentra su rastro completo.
- **Privacidad:** `authorization`, `clave`, `token` y demás campos sensibles se **enmascaran**; un test comprueba que ni la contraseña ni el token llegan al fichero.
- **Consulta:** `docker compose logs -f api`, el fichero del volumen o `GET /api/v1/logs?limite=50` (ADMIN).

### Métricas

| Métrica | Dónde | Uso |
|---|---|---|
| Duración de cada petición (ms) | Línea de log del middleware | Detectar rutas lentas |
| Estado de dependencias | `GET /health` → `persistencia`, `xml`, `ffprobe` | Comprobar el despliegue y los clientes (Android usa *Comprobar servidor*) |
| Totales del anuario | `GET /informes/anuario` → `total`, `porCasa`, `porRol`, `conRetrato`, `conAutorretrato`, `conVideo`, `conUbicacionMuggle`, `conVarita` | Informe PDF y barras del escritorio |
| Recuento por casa | `GET /casas` | Filtros con número |
| Resultado de cada importación | Respuesta de `/import/potterdb` y tabla `importacion` | `importados`, `actualizados`, `conservados`, `reutilizados`, `descartados`, `pendientes` |
| Datos pendientes de revisar | `GET /reviews?estado=PENDIENTE` | Calidad del dato |
| Estado de la caché | `GET /cache/anu/estado` | `version`, `generadoEn`, `total`, `sha256` |

> No hay un sistema de métricas externo (Prometheus o similar): las métricas salen de los logs y de estos endpoints. Ver [8 · Mejoras](8-Problemas-y-mejoras#82-qué-mejoraríamos-con-más-tiempo).

Los clientes también registran eventos: Android escribe `files/logs/codeforge.log` (512 KiB con rotación, sin credenciales) y el escritorio usa `System.Logger` sin escribir nunca el token.

---

## 4.5 Estructura del código

```text
backend/app/
  main.py          arranque y ciclo de vida
  contenedor.py    construye repos y servicios
  deps.py          sesion_actual, editor, solo_admin
  core/            config, logging, errors, security (JWT + Argon2id), middleware, migraciones, texto
  modelos/         dominio.py: modelo canónico Pydantic
  routers/         auth, casas, personajes, media, cache, export, importacion, revision, xml, informes, logs, salud
  servicios/       personajes, importacion, normalizador, revision, medios, xml_anuario, csv_io, cache, informes, binario
  repos/           base (Protocol), postgres, basex, memoria, medios
```

UML completo del servidor (paquetes, clases, secuencia y estados): [Anexo B.1 · UML del backend](Anexo-B1-UML-Backend).

---

## Siguiente

- [5 · Persistencia de datos](5-Persistencia-de-datos)

[Volver al inicio](Home)
