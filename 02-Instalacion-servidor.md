# 02 · Instalación del servidor (API)

El servidor es el **núcleo** del anuario: importa de PotterDB, valida, guarda en PostgreSQL y BaseX, gestiona imágenes y vídeos, y genera CSV, la caché `.anu` y los datos de los informes. Los tres clientes solo hablan con él.

Tienes dos formas de arrancarlo. Empieza por la **A** (Docker, igual que el despliegue real); la **B** sirve para desarrollar sin bases de datos.

---

## Antes de empezar

- Haber completado [01 · Requisitos](01-Requisitos) (Git y Docker).
- Trabajar desde la carpeta `backend/` del repositorio.
- Tener libres los puertos **8000** (API), **5432** (PostgreSQL) y **1984** (BaseX), o cambiarlos (ver Paso 2).

---

## Opción A · Docker Compose (recomendado)

### Paso 1 — Crear `backend/.env`

```powershell
cd <ruta-del-repositorio>\backend
Copy-Item .env.example .env        # Linux/macOS: cp .env.example .env
```

`.env` **no se versiona**. Antes de una demo fuera de casa, cambia en él al menos:

```dotenv
ANUARIO_JWT_SECRETO=<una-cadena-larga-y-aleatoria>
ANUARIO_ADMIN_CLAVE=<clave-del-admin>
ANUARIO_AUROR_CLAVE=<clave-del-auror>
```

### Paso 2 — (Opcional) Cambiar puertos ocupados

| Variable | Defecto | Servicio |
|---|---|---|
| `ANUARIO_PUERTO` | 8000 | API |
| `ANUARIO_PG_PUERTO` | 5432 | PostgreSQL |
| `ANUARIO_BASEX_PUERTO` | 1984 | BaseX |

### Paso 3 — Construir y levantar

```powershell
docker compose up -d --build
```

La primera vez tarda unos minutos. Qué ocurre:

1. Se construye la imagen `anuario-api:local` (Python 3.12, FastAPI, ffmpeg).
2. PostgreSQL 16 crea el volumen `pgdata` y ejecuta `sql/01_tipos.sql`, `02_esquema.sql` y `03_semilla.sql`.
3. Arranca BaseX.
4. La API espera a PostgreSQL (`healthcheck`), aplica las migraciones de `sql/migraciones` que falten, siembra las cuentas ADMIN y AUROR, espera a BaseX (hasta 40 s) y crea los documentos XML que falten.

### Paso 4 — Comprobar

```powershell
docker compose ps
curl.exe http://127.0.0.1:8000/health
```

✅ Los tres contenedores (`anuario-api`, `anuario-postgres`, BaseX) aparecen como `running` y `/health` responde:

```json
{"estado":"ok","version":"0.1.0","entorno":"demo","dependencias":{"persistencia":"postgresql","xml":"basex","ffprobe":true}}
```

Si `persistencia` dice `memoria`, la API no ha recibido `ANUARIO_DATABASE_URL`: revisa el `.env`.

### Paso 5 — Iniciar sesión

```powershell
curl.exe -s -X POST http://127.0.0.1:8000/api/v1/auth/token `
  -H "Content-Type: application/json" `
  -d '{\"correo\":\"admin@anuario.local\",\"clave\":\"Admin12345\"}'
```

✅ Respuesta con `access_token`, `token_type: "bearer"`, `expires_in: 1800` y `rol: "ADMIN"`.

Cuentas sembradas por defecto (cámbialas en `.env`):

| Rol | Correo | Clave |
|---|---|---|
| ADMIN | `admin@anuario.local` | `Admin12345` |
| AUROR | `auror@anuario.local` | `Auror12345` |

### Paso 6 — Cargar personajes

La base arranca vacía. Importa fichas desde PotterDB:

```powershell
docker compose exec api python -m app.volcado 5     # cinco páginas
docker compose exec api python -m app.volcado       # todo el catálogo
```

O una a una desde el escritorio (**Importar**) o con `POST /api/v1/import/potterdb`.

✅ `curl.exe "http://127.0.0.1:8000/api/v1/characters?tamano=5"` devuelve `total` mayor que 0.

### Paso 7 — Usar Swagger

1. Abre <http://127.0.0.1:8000/docs>.
2. Ejecuta `POST /api/v1/auth/token` con una cuenta y copia el `access_token`.
3. Pulsa **Authorize** y pega **solo el token** (Swagger añade `Bearer`).
4. Prueba cualquier ruta.

También: `/redoc` y `/openapi.json`. BaseX REST en <http://127.0.0.1:1984/rest> (usuario `admin`).

### Paso 8 — Parar y limpiar

```powershell
docker compose down          # para; conserva base, XML y medios
docker compose down -v       # borra los volúmenes y vuelve a sembrar al levantar
```

---

## Opción B · Sin Docker (modo memoria)

```powershell
cd backend
uv venv --python 3.12
uv pip install -e ".[dev]"
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

Sin `ANUARIO_DATABASE_URL` ni `ANUARIO_BASEX_URL` arranca con **repositorios en memoria** y seis personajes de ejemplo. Es suficiente para probar la API y los clientes; los datos se pierden al parar.

✅ `Uvicorn running on http://127.0.0.1:8000` y `/health` con `"persistencia":"memoria"`.

Para usar los servicios reales sin contenerizar la API: `docker compose up -d postgres basex` y apunta `ANUARIO_DATABASE_URL` y `ANUARIO_BASEX_URL` a `127.0.0.1`.

---

## Acceso desde otros dispositivos

La API escucha en `0.0.0.0` dentro del contenedor. Para usarla desde un móvil de la misma red:

1. Averigua la IP del PC: `ipconfig` → `Dirección IPv4`.
2. Permite el puerto 8000 en el cortafuegos (Windows avisa la primera vez: marca **red privada**).
3. Desde el móvil: `http://<IP_DEL_PC>:8000/health`.

✅ El navegador del móvil muestra el JSON de salud.

---

## Pruebas y calidad del servidor

```powershell
cd backend
uv run --extra dev pytest --cov=app --cov-fail-under=80
uv run --extra dev ruff check .
uv run --extra dev mypy app
```

La suite usa los repositorios en memoria: **no necesita** PostgreSQL ni BaseX. Las pruebas de vídeo se saltan si no hay `ffprobe`. Resultado verificado en [Home · Estado comprobado](Home#4-estado-comprobado).

---

## Qué hay dentro de `backend/`

```text
backend/
  app/
    main.py          # crear_aplicacion(): logs, contenedor y ciclo de vida
    contenedor.py    # elige PostgreSQL/BaseX o memoria según las variables
    deps.py          # sesion_actual, editor, solo_admin
    volcado.py       # volcado masivo desde PotterDB
    core/            # config, logs JSON, errores, JWT, Argon2id, migraciones, middleware
    modelos/         # modelo canónico (camelCase en JSON)
    repos/           # protocolos + memoria + PostgreSQL + BaseX + almacén de medios
    servicios/       # catálogo, medios, importación, normalizador, revisión, CSV, XML, caché, informes
    routers/         # entrada HTTP: valida, delega y serializa
  sql/               # tipos, dominio, esquema con herencia y semilla
    migraciones/     # 001…004, aplicadas al arrancar
  xsd/anuario.xsd    # valida la ficha editorial
  tests/             # pytest
  Dockerfile · docker-compose.yml · .env.example · pyproject.toml · uv.lock
```

Cómo encajan las capas: [14 · Arquitectura](14-Arquitectura).

---

## Siguiente paso

- Usar la API: [06 · Uso de la API](06-Uso-servidor)
- Conectar el escritorio: [03 · Instalación del escritorio](03-Instalacion-escritorio)
- Conectar la app Android: [04 · Instalación de Android](04-Instalacion-android)

[Volver al índice](Home)
