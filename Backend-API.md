# Backend · API REST

**Carpeta:** `backend/` · **Stack:** Python 3.12, FastAPI, PostgreSQL 16, BaseX, Docker Compose

## Para qué sirve

Es el **único punto con lógica y acceso a datos**. Importa personajes de PotterDB bajo
demanda, los normaliza y los conserva en cinco formatos para que los tres clientes
consuman una única API:

- **Catálogo:** listar con búsqueda, filtro por casa y rol, orden y paginación; ficha; alta,
  edición parcial (`PATCH`) y baja lógica.
- **Relleno desde PotterDB:** trae una ficha o candidatos, la normaliza y la guarda sin pisar
  lo editado a mano.
- **Medios:** autorretratos y vídeos ≤ 60 s, validados por su contenido real y servidos con
  `ETag` y `Range`.
- **Geolocalización muggle:** guarda el lugar favorito enviado por Android como tipo compuesto.
- **Ficha editorial XML:** biografía, citas, curiosidades y etiquetas en BaseX, validadas con XSD.
- **Intercambio y caché:** CSV y sobre binario MessagePack `.anu` para consulta offline.
- **Informes y revisión:** datos agregados para JasperReports y cola de datos dudosos.

## Cómo está hecho

```
backend/
├── app/
│   ├── main.py          crear_aplicacion(): logs, contenedor, ciclo de vida
│   ├── contenedor.py    construye repos y servicios (Postgres/BaseX o memoria)
│   ├── deps.py          dependencias: sesion_actual, editor, solo_admin
│   ├── core/            config, logs JSON, errores, JWT, Argon2id, migraciones, middleware
│   ├── modelos/         modelo canónico (alias camelCase del contrato)
│   ├── repos/           protocolos + memoria + PostgreSQL + BaseX + almacén de medios
│   ├── servicios/       catálogo, medios, importación, normalizador, revisión, CSV, XML, caché, informes
│   ├── routers/         entrada HTTP: valida, delega y serializa
│   └── volcado.py       volcado masivo desde PotterDB (línea de comandos)
├── sql/                 tipos, dominio, esquema con herencia y semilla
│   └── migraciones/     001…004, aplicadas al arrancar sobre volúmenes existentes
├── xsd/anuario.xsd      valida la ficha editorial antes de entrar en BaseX
├── tests/               pytest con TestClient y repositorios en memoria
├── Dockerfile · docker-compose.yml · .env.example · pyproject.toml
```

### Recorrido de una petición

1. `TrazadorMiddleware` asigna un id (o reutiliza `X-Request-Id`) y lo mete en el contexto de log.
2. Si la ruta lo exige, `sesion_actual` valida el `Authorization: Bearer` (JWT HS256) y saca el rol.
3. El router valida con Pydantic y llama al servicio, que usa los repositorios.
4. Los errores salen por `core/errors.py` como `{codigo, mensaje, traza_id, detalles?}`.
5. El middleware escribe una línea de log (método, ruta, estado, duración, rol).

### Arranque

`main.crear_aplicacion()` → configura logs → construye el contenedor → crea carpetas de
datos → aplica migraciones pendientes (`schema_version`) → siembra cuentas demo → espera a
BaseX (hasta 40 s) y crea los documentos que falten.

### Reglas importantes

- **Precedencia de lo editado:** `campos_editados` guarda qué campos tocó el anuario; la
  reimportación no los pisa salvo `forzarOrigen: true`.
- **Medios por hash:** los binarios se guardan como `<sha256>` en `datos/medios`; el mismo
  fichero no ocupa dos veces.
- **El XML editorial nunca se reconstruye desde la importación**: solo se fusiona la identidad.

Modelo de datos completo: [[Modelo UML]].

---

## Guía de uso

### 1. Arrancar con Docker (recomendado)

Requisito: Docker Desktop o Docker Engine con `compose`.

```bash
git clone https://github.com/dm2-ethazi/Reto3-CodeForge.git
cd Reto3-CodeForge/backend
cp .env.example .env          # PowerShell: Copy-Item .env.example .env
docker compose up -d --build
curl http://127.0.0.1:8000/health
```

| URL | Qué es |
| --- | --- |
| `http://127.0.0.1:8000/docs` | Swagger interactivo |
| `http://127.0.0.1:8000/redoc` | ReDoc |
| `http://127.0.0.1:8000/openapi.json` | Contrato OpenAPI |
| `http://127.0.0.1:1984/rest` | BaseX REST (usuario `admin`) |

Cuentas de la demo (cámbialas en `.env` junto con `ANUARIO_JWT_SECRETO` antes de una demo pública):

| Rol | Correo | Clave |
| --- | --- | --- |
| ADMIN | `admin@anuario.local` | `Admin12345` |
| AUROR | `auror@anuario.local` | `Auror12345` |

### 2. Arrancar sin Docker (modo memoria)

```bash
cd backend
python -m venv .venv
source .venv/Scripts/activate     # Linux/macOS: source .venv/bin/activate
pip install -e ".[dev]"
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

Sin `ANUARIO_DATABASE_URL` ni `ANUARIO_BASEX_URL` arranca en memoria con seis personajes de
ejemplo. Para usar los servicios reales, levanta solo `postgres` y `basex` con Compose y
apunta las variables a `127.0.0.1`.

### 3. Obtener un token y usar la API

```bash
# Login
curl -s -X POST http://127.0.0.1:8000/api/v1/auth/token \
  -H "Content-Type: application/json" \
  -d '{"correo":"admin@anuario.local","clave":"Admin12345"}'
# → {"access_token":"...","token_type":"bearer","expires_in":1800,"rol":"ADMIN"}

TOKEN=...   # pega el access_token

# Listar Gryffindor, página 1
curl "http://127.0.0.1:8000/api/v1/characters?casa=Gryffindor&page=1&tamano=20"

# Importar una ficha desde PotterDB (ADMIN)
curl -X POST http://127.0.0.1:8000/api/v1/import/potterdb \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"slug":"harry-potter"}'

# Guardar el lugar muggle (AUROR/ADMIN)
curl -X PUT http://127.0.0.1:8000/api/v1/characters/<id>/ubicacion \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"latitud":51.5074,"longitud":-0.1278,"nombreLugar":"Londres"}'

# Subir autorretrato
curl -X POST http://127.0.0.1:8000/api/v1/characters/<id>/imagen \
  -H "Authorization: Bearer $TOKEN" -F "archivo=@foto.jpg"
```

> El nombre exacto de los campos multipart y JSON está en `/docs`: es la referencia viva del contrato.

### 4. Endpoints (`/api/v1`)

| Método | Ruta | Rol |
| --- | --- | --- |
| GET | `/health` | público |
| POST · GET | `/auth/token` · `/auth/yo` | público · autenticado |
| GET | `/casas` | público |
| GET | `/characters` (`q`, `casa`, `rol`, `orden`, `page`, `tamano`) | público |
| GET | `/characters/{id}` | público |
| POST · PATCH | `/characters` · `/characters/{id}` | AUROR, ADMIN |
| DELETE | `/characters/{id}` | ADMIN |
| PUT | `/characters/{id}/ubicacion` | AUROR, ADMIN |
| POST | `/characters/{id}/imagen` · `/video` | AUROR, ADMIN |
| GET | `/media/{sha256}` · `/media/{sha256}/miniatura` | público |
| GET | `/cache/anu` · `/cache/anu/estado` | público |
| GET | `/export/csv` | AUROR, ADMIN |
| POST | `/import/potterdb` · `/import/csv` | ADMIN |
| GET · PATCH | `/reviews` · `/reviews/{id}` | ADMIN |
| GET | `/xml/characters` · `/xml/characters/{slug}` | público |
| PUT · POST | `/xml/characters/{slug}` · `/xml/reindexar`, `/xml/validar`, `/xml/consulta` | ADMIN |
| GET | `/informes/anuario` | AUROR, ADMIN |
| GET | `/logs?limite=1..200` | ADMIN |

Alias antiguos en castellano (`/personajes`, `/xml/personajes`, `/importacion`) siguen
funcionando pero no aparecen en el OpenAPI.

### 5. Importación bajo demanda

`POST /import/potterdb` acepta `{"slug": "harry-potter"}` o
`{"busqueda": "Potter", "casa": "Gryffindor", "maximo": 5}`. Devuelve
`{importados, actualizados, conservados, reutilizados, descartados, origen, pendientes, personajeId}`
o, si hay varias coincidencias, `candidatos` sin guardar nada.

Para preparar una máquina nueva con todo el catálogo:

```bash
python -m app.volcado        # todo el catálogo
python -m app.volcado 5      # cinco páginas
```

### 6. Revisar datos dudosos

Lo que no se puede normalizar sin dudas se guarda con un valor seguro y el original va a
`revision_pendiente`:

| Motivo | Cuándo |
| --- | --- |
| `DESCONOCIDO` | casa o rol fuera del dominio |
| `AMBIGUO` | dos años o dos categorías de rol |
| `FUERA_DE_RANGO` | año fuera de 1000–2026, varita ≤ 0 o > 40 cm |
| `SOBRE_LIMITE` | textos más largos que el límite |
| `FORMATO` | longitud sin número, `id` de origen no UUID |
| `APROXIMADO` | «circa», «c.», «antes de»… |

```bash
GET   /reviews?estado=PENDIENTE&personaje=harry-potter
PATCH /reviews/{id}   {"accion":"ACEPTAR","valor":"Slytherin"}   # o {"accion":"DESCARTAR"}
```

### 7. Editar el XML editorial

`PUT /xml/characters/{slug}` con `{biografia, citas, curiosidades, etiquetas}`. Se valida con
el XSD, se escribe con XQuery Update y devuelve `ETag`. Si se manda `If-Match` con una huella
antigua → `409 CONFLICTO_EDICION` (otra persona lo cambió).

### 8. Variables de entorno (prefijo `ANUARIO_`)

| Variable | Uso | Defecto |
| --- | --- | --- |
| `ANUARIO_JWT_SECRETO` | Firma HS256 | secreto de desarrollo |
| `ANUARIO_DATABASE_URL` | DSN PostgreSQL | vacío → memoria |
| `ANUARIO_BASEX_URL` / `_USUARIO` / `_CLAVE` | BaseX REST | vacío → memoria |
| `ANUARIO_BASEX_ESPERA_S` | Espera a BaseX | 40 |
| `ANUARIO_DATOS_DIR` | Medios, caché, exportaciones, logs | `datos` |
| `ANUARIO_ADMIN_CORREO` / `_CLAVE` | Cuenta ADMIN sembrada | — |
| `ANUARIO_AUROR_CORREO` / `_CLAVE` | Cuenta AUROR sembrada | — |
| `ANUARIO_SEMBRAR_DEMO` | 6 personajes sin PostgreSQL | `true` |
| `ANUARIO_POTTERDB_URL` | API externa | `https://api.potterdb.com/v1` |
| `ANUARIO_POTTERDB_IMAGENES` | Descargar retrato al importar | `true` |
| `ANUARIO_PUERTO` / `_PG_PUERTO` / `_BASEX_PUERTO` | Puertos del host | 8000 / 5432 / 1984 |

### 9. Operación y problemas frecuentes

```bash
docker compose logs -f api                                   # logs en vivo
docker compose exec api tail -f /app/datos/logs/backend.log  # fichero de logs
docker compose down                                          # parar (conserva datos)
docker compose down -v                                       # borrar base, XML y medios
ANUARIO_PUERTO=8080 docker compose up -d                     # otro puerto
```

- **Docker no arranca:** espera a que Docker Desktop esté en verde.
- **BaseX no responde:** la API reintenta 40 s; si el volumen está corrupto, `down -v`.
- **Puerto ocupado:** cambia la variable en `.env`.
- **Mac ARM:** añade `platform: linux/amd64` al servicio `basex`.
- **Acceso desde el móvil:** usa `http://IP-DEL-EQUIPO:8000` y permite la red privada en el cortafuegos.
