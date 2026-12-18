# 06 · Uso de la API (servidor)

La API es el **único punto de entrada** a los datos. Ningún cliente habla con PostgreSQL, BaseX ni PotterDB: todos piden a la API y la API decide dónde leer y escribir.

Base: `http://127.0.0.1:8000/api/v1` (local) o `https://anuario-api.tailcfa8c2.ts.net/api/v1` (desplegada). Los ejemplos usan PowerShell con `curl.exe`.

---

## 1. Conceptos básicos

| Concepto | Cómo funciona |
|---|---|
| Autenticación | `POST /auth/token` devuelve un **JWT HS256** que dura 30 min y lleva el rol dentro. Se envía como `Authorization: Bearer <token>`. La API no guarda sesiones. |
| Roles | `VISITANTE` lee · `AUROR` además edita y sube medios · `ADMIN` además borra, importa, revisa y edita el XML. |
| JSON | Campos en **camelCase** (`anioNacimiento`, `ubicacionMuggle`, `nombreLugar`). |
| Errores | Siempre `{"codigo","mensaje","traza_id","detalles?"}`, nunca una traza técnica. |
| Trazabilidad | Cada respuesta lleva `X-Request-Id`, el mismo id de los logs. |
| Documentación viva | `/docs` (Swagger), `/redoc`, `/openapi.json`. |

---

## 2. Rutas

| Método | Ruta | Rol |
|---|---|---|
| GET | `/health` (fuera de `/api/v1`) | público |
| POST · GET | `/auth/token` · `/auth/yo` | público · autenticado |
| GET | `/casas` | público |
| GET | `/characters` (`q`, `casa`, `rol`, `orden`, `page`, `tamano`) | público |
| GET | `/characters/{id}` | público |
| POST · PATCH | `/characters` · `/characters/{id}` | AUROR, ADMIN |
| DELETE | `/characters/{id}` (baja lógica) | ADMIN |
| PUT | `/characters/{id}/ubicacion` | AUROR, ADMIN |
| POST | `/characters/{id}/imagen` · `/characters/{id}/video` | AUROR, ADMIN |
| GET | `/media/{sha256}` · `/media/{sha256}/miniatura` | público |
| GET | `/cache/anu` · `/cache/anu/estado` | público |
| GET | `/export/csv` | AUROR, ADMIN |
| POST | `/import/potterdb` · `/import/csv` | ADMIN |
| GET · PATCH | `/reviews` · `/reviews/{id}` | ADMIN |
| GET | `/xml/characters` · `/xml/characters/{slug}` | público |
| PUT · POST | `/xml/characters/{slug}` · `/xml/reindexar` · `/xml/validar` · `/xml/consulta` | ADMIN |
| GET | `/informes/anuario` | AUROR, ADMIN |
| GET | `/logs?limite=1..200` | ADMIN |

Los alias antiguos en castellano (`/personajes`, `/xml/personajes`, `/importacion`) siguen funcionando, pero no aparecen en el OpenAPI.

---

## 3. Salud y autenticación

```powershell
curl.exe http://127.0.0.1:8000/health

$r = curl.exe -s -X POST http://127.0.0.1:8000/api/v1/auth/token `
  -H "Content-Type: application/json" `
  -d '{\"correo\":\"admin@anuario.local\",\"clave\":\"Admin12345\"}' | ConvertFrom-Json
$TOKEN = $r.access_token
curl.exe -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8000/api/v1/auth/yo
```

✅ `/auth/yo` devuelve tu correo y tu rol. Sin token responde `401 NO_AUTENTICADO`.

---

## 4. Catálogo

### Listar y buscar

```powershell
curl.exe "http://127.0.0.1:8000/api/v1/characters?q=potter&casa=Gryffindor&page=1&tamano=20"
```

Respuesta paginada:

```json
{"total": 3, "pagina": 1, "tamano": 20, "paginas": 1,
 "elementos": [{"id": "…", "slug": "harry-potter", "nombre": "Harry Potter",
                "casa": "Gryffindor", "rol": "Estudiante", "alias": ["…"],
                "retrato": "…", "actualizadoEn": "…"}]}
```

`q` busca por nombre, alias y descripción (búsqueda textual de PostgreSQL). `casa` admite `Gryffindor`, `Slytherin`, `Ravenclaw`, `Hufflepuff` y `SinCasa`.

### Ficha completa

```powershell
curl.exe http://127.0.0.1:8000/api/v1/characters/<id>
```

Incluye varita, ubicación muggle, medios, perfil (especie, género, linaje, patronus, animago, nacimiento) y el bloque editorial.

### Alta, edición y baja

```powershell
# Alta (AUROR/ADMIN). El slug se deriva del nombre si no se envía.
curl.exe -X POST http://127.0.0.1:8000/api/v1/characters -H "Authorization: Bearer $TOKEN" `
  -H "Content-Type: application/json" `
  -d '{\"nombre\":\"Neville Longbottom\",\"casa\":\"Gryffindor\",\"rol\":\"Estudiante\"}'

# Edición parcial: solo lo que cambia
curl.exe -X PATCH http://127.0.0.1:8000/api/v1/characters/<id> -H "Authorization: Bearer $TOKEN" `
  -H "Content-Type: application/json" -d '{\"rol\":\"Profesor de Herbología\"}'

# Baja lógica (ADMIN)
curl.exe -X DELETE http://127.0.0.1:8000/api/v1/characters/<id> -H "Authorization: Bearer $TOKEN"
```

Lo que se edita a mano queda marcado en `campos_editados`: una reimportación de PotterDB **no** lo pisa.

---

## 5. Medios y ubicación

```powershell
# Autorretrato: JPEG, PNG o WebP, hasta 5 MB
curl.exe -X POST http://127.0.0.1:8000/api/v1/characters/<id>/imagen `
  -H "Authorization: Bearer $TOKEN" -F "archivo=@foto.jpg"

# Vídeo: MP4, hasta 80 MB y 60 s
curl.exe -X POST http://127.0.0.1:8000/api/v1/characters/<id>/video `
  -H "Authorization: Bearer $TOKEN" -F "archivo=@saludo.mp4"

# Lugar muggle favorito
curl.exe -X PUT http://127.0.0.1:8000/api/v1/characters/<id>/ubicacion `
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" `
  -d '{\"latitud\":51.752022,\"longitud\":-1.257677,\"nombreLugar\":\"The Eagle and Child\"}'
```

Reglas:

- El tipo se comprueba por el **contenido real**, no por la extensión.
- El vídeo se mide con `ffprobe` y se rechaza si pasa de 60 s; `ffmpeg` extrae un póster.
- Los ficheros se guardan como `datos/medios/<sha256>`: el mismo fichero no ocupa dos veces.
- `GET /media/{sha256}` responde con `ETag`, `304` y `Range` (el vídeo se reproduce sin descargarlo entero).

---

## 6. Importar desde PotterDB (ADMIN)

```powershell
# Una ficha por slug
curl.exe -X POST http://127.0.0.1:8000/api/v1/import/potterdb -H "Authorization: Bearer $TOKEN" `
  -H "Content-Type: application/json" -d '{\"slug\":\"harry-potter\"}'

# Búsqueda
curl.exe -X POST http://127.0.0.1:8000/api/v1/import/potterdb -H "Authorization: Bearer $TOKEN" `
  -H "Content-Type: application/json" -d '{\"busqueda\":\"Potter\",\"casa\":\"Gryffindor\",\"maximo\":5}'
```

Respuesta: `{importados, actualizados, conservados, reutilizados, descartados, origen, pendientes, personajeId}`. Si la búsqueda tiene varias coincidencias devuelve `candidatos` **sin guardar nada**. Con `"forzarOrigen": true` se aceptan los valores de PotterDB aunque estén editados a mano.

Si la ficha trae imagen, se descarga como retrato (JPEG de 1080 px con miniatura) sin pisar uno existente.

---

## 7. Revisión de datos dudosos (ADMIN)

Lo que no se puede normalizar sin dudas no bloquea la importación: se guarda un valor seguro y el original va a la cola de revisión.

| Motivo | Cuándo |
|---|---|
| `DESCONOCIDO` | Casa o rol fuera del dominio |
| `AMBIGUO` | Dos años distintos o dos categorías de rol |
| `FUERA_DE_RANGO` | Año fuera de 1000–2026; varita ≤ 0 o > 40 cm |
| `SOBRE_LIMITE` | Nombre > 80, alias > 60, madera > 40, núcleo > 60, descripción > 4000 |
| `FORMATO` | Longitud de varita sin número; `id` de origen que no es UUID |
| `APROXIMADO` | «circa», «c.», «antes de»… |

```powershell
curl.exe -H "Authorization: Bearer $TOKEN" "http://127.0.0.1:8000/api/v1/reviews?estado=PENDIENTE"
curl.exe -X PATCH http://127.0.0.1:8000/api/v1/reviews/<id> -H "Authorization: Bearer $TOKEN" `
  -H "Content-Type: application/json" -d '{\"accion\":\"ACEPTAR\",\"valor\":\"Slytherin\"}'
# o {"accion":"DESCARTAR"}
```

`ACEPTAR` sin `valor` aplica la propuesta. Reimportar no duplica pendientes ni vuelve a preguntar lo ya resuelto.

---

## 8. XML editorial (BaseX)

```powershell
curl.exe http://127.0.0.1:8000/api/v1/xml/characters/harry-potter -i     # anota el ETag
curl.exe -X PUT http://127.0.0.1:8000/api/v1/xml/characters/harry-potter `
  -H "Authorization: Bearer $TOKEN" -H "If-Match: <etag>" -H "Content-Type: application/json" `
  -d '{\"biografia\":[\"…\"],\"citas\":[],\"curiosidades\":[],\"etiquetas\":[\"gryffindor\"]}'
```

Se valida contra `xsd/anuario.xsd` y se escribe con XQuery Update. Si el `If-Match` es antiguo → `409 CONFLICTO_EDICION`. `POST /xml/reindexar` crea los documentos que falten y fusiona solo la identidad: **nunca** reconstruye la biografía. `POST /xml/consulta` ejecuta XQuery de lectura.

---

## 9. CSV, caché `.anu`, informes y logs

```powershell
curl.exe -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8000/api/v1/export/csv -o anuario.csv
curl.exe http://127.0.0.1:8000/api/v1/cache/anu/estado
curl.exe http://127.0.0.1:8000/api/v1/cache/anu -o anuario.anu
curl.exe -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8000/api/v1/informes/anuario
curl.exe -H "Authorization: Bearer $TOKEN" "http://127.0.0.1:8000/api/v1/logs?limite=50"
```

- **CSV:** una fila por personaje; se reimporta con `POST /import/csv`.
- **`.anu`:** sobre MessagePack con `version`, `generadoEn`, `total`, `personajes` y `sha256`. Es caché de lectura regenerable, **no** copia de seguridad.
- **Informes:** recuentos por casa, rol y material para el PDF que compone el escritorio.
- **Logs:** últimas líneas de `datos/logs/backend.log` (JSON, credenciales ya enmascaradas).

---

## 10. Tabla de errores

| HTTP | `codigo` | Cuándo |
|---|---|---|
| 401 | `NO_AUTENTICADO` | Token ausente, caducado o inválido; credenciales incorrectas |
| 403 | `SIN_PERMISO` | El rol del token no permite la operación |
| 404 | `NO_ENCONTRADO` | El recurso no existe |
| 405 | `METODO_NO_PERMITIDO` | Método HTTP no admitido en esa ruta |
| 409 | `CONFLICTO_EDICION` | El XML cambió desde que lo leíste (`If-Match`) |
| 409 | `REVISION_YA_RESUELTA` | Se intenta decidir un pendiente ya resuelto |
| 413 | `MEDIO_DEMASIADO_GRANDE` | Imagen > 5 MB o vídeo > 80 MB |
| 415 | `MEDIO_NO_VALIDO` | Tipo real no admitido o vídeo de más de 60 s |
| 422 | `VALIDACION` | Cuerpo o parámetros inválidos (`detalles` señala el campo) |
| 422 | `XML_INVALIDO` | La editorial no cumple el XSD |
| 502 | `IMPORTACION_ERROR` | PotterDB no responde o devuelve algo inutilizable |
| 500 | `ERROR_INTERNO` | Fallo inesperado; queda en el log con su `traza_id` |

---

## 11. Clientes que consumen esta API

| Cliente | Qué usa |
|---|---|
| [Escritorio](07-Uso-escritorio) | Todo: catálogo, CRUD, medios, ubicación, importación, revisión, XML, CSV, informes, caché |
| [Android](08-Uso-android) | Catálogo, ficha, imagen, vídeo, ubicación, caché `.anu`, `/health` |
| [Unity](09-Uso-unity) | `GET /characters?q=` y `GET /characters/{id}`, imágenes |

---

## Siguiente paso

- [07 · Uso del cliente de escritorio](07-Uso-escritorio)
- [14 · Arquitectura](14-Arquitectura) para ver cómo se procesa cada petición por dentro

[Volver al índice](Home)
