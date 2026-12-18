# 5 · Persistencia de datos

El anuario usa **varios almacenes**, cada uno para lo que mejor sabe hacer. La regla: **cada dato tiene un solo dueño**. Solo la API lee y escribe en ellos.

---

## 5.1 Tipos de almacenamiento utilizados

| Almacén | Tecnología | Qué guarda | Volumen Docker |
|---|---|---|---|
| **Base relacional** (fuente de verdad) | PostgreSQL 16, **objeto-relacional** | Fichas, medios (metadatos), usuarios, revisiones, importaciones | `pgdata` |
| **Base XML nativa** | BaseX 12.4 (REST + XQuery) | Ficha editorial: biografía, citas, curiosidades, etiquetas | `basexdata` |
| **Ficheros** | Disco, nombrados por SHA-256 | Imágenes, vídeos, pósteres, miniaturas | `datos` (`datos/medios`) |
| **JSON de origen** | Columna `JSONB` en PostgreSQL | La respuesta original de PotterDB de cada ficha | `pgdata` |
| **CSV** | Fichero de texto | Exportación e importación del catálogo | se genera a petición |
| **Binario `.anu`** | MessagePack + SHA-256 | Caché de lectura sin conexión | `datos/exportaciones` (servidor), `~/.anuario/` (escritorio), almacenamiento privado (Android) |
| **Instantáneas** | MessagePack | Copia de lo importado tras cada importación | `datos/instantaneas` |
| **Logs** | JSON por líneas | Eventos del backend (rotación diaria, 30 días) | `datos/logs` |

### Mecanismos objeto-relacionales de PostgreSQL

| Mecanismo | Uso en el anuario |
|---|---|
| `CREATE TYPE tipo_varita` | Madera, núcleo y longitud en **una** columna |
| `CREATE TYPE tipo_ubicacion` | Latitud, longitud y nombre del lugar muggle en **una** columna |
| `CREATE DOMAIN casa_hogwarts` | Lista cerrada de casas validada por la propia base |
| `TEXT[]` con índice GIN | Alias y `campos_editados` sin tabla de detalle |
| `INHERITS` | `personal_hogwarts` hereda de `personaje` y añade cargo y departamento |
| `JSONB` | `datos_origen`: el JSON de PotterDB tal cual, para procedencia y migraciones |
| *Trigger* | `tr_personaje_actualizado` mantiene `actualizado_en` |

Esquema: `backend/sql/01_tipos.sql`, `02_esquema.sql`, `03_semilla.sql`. Diagrama entidad-relación en [3 · Modelo de datos](3-Modelo-de-datos#32-relación-entre-ellas).

---

## 5.2 Cómo se almacenan y se recuperan los datos

### PostgreSQL

| Operación | Cómo |
|---|---|
| Crear el esquema | Con el volumen vacío, `initdb` ejecuta `sql/*.sql` |
| Evolucionar el esquema | Al arrancar, la API aplica las migraciones de `sql/migraciones` (001…004) que falten en `schema_version`. Así un volumen antiguo se actualiza sin borrar datos |
| Escribir | `psycopg` con SQL parametrizado y casts explícitos (`%s::tipo_ubicacion`, `%s::tipo_varita`) para que la base valide el tipo |
| Importar | `INSERT … ON CONFLICT (slug) DO UPDATE` que respeta `campos_editados` |
| Medios | `INSERT … ON CONFLICT (sha256) DO NOTHING`: el mismo fichero no se duplica |
| Borrar | **Baja lógica**: `eliminado = true`; la fila se conserva (hechos y procedencia) pero deja de listarse. Sus medios se desvinculan y se liberan del disco |
| Leer | Listado con filtros (`casa`, `rol`), búsqueda `ILIKE` en nombre, alias (`unnest(alias)`) y lugar/país de nacimiento, orden y `LIMIT/OFFSET` |

### BaseX

| Operación | Cómo |
|---|---|
| Acceso | API REST de BaseX por HTTP (servicio `basex`, usuario `admin`) |
| Crear | `crear_si_falta`: un documento por slug cuando nace la ficha o al reindexar |
| Sincronizar identidad | `fusionar_identidad`: XQuery Update que cambia solo `slug`, `casa`, `rol` y `nombre` |
| Guardar editorial | Se valida con el XSD y se reemplaza el nodo: `replace node …/editorial with $nuevo` |
| Leer | Por slug, listado filtrado o XQuery libre de solo lectura (`POST /xml/consulta`) |
| Conflictos | `ETag` del documento + `If-Match` → `409 CONFLICTO_EDICION` |

### Ficheros multimedia

1. Se calcula el **SHA-256** del contenido y se comprueba el tipo real.
2. Se guarda como `datos/medios/<sha256>` (y su póster o miniatura); `indice.json` lleva el índice.
3. PostgreSQL guarda solo la huella en `material` y la referencia en la ficha.
4. Se sirve con `GET /media/{sha256}`: `ETag` = huella, `304 Not Modified` y peticiones parciales `Range` para el vídeo.

### Caché `.anu` en los clientes

| Cliente | Dónde | Cómo se protege |
|---|---|---|
| Escritorio | `~/.anuario/anuario.anu` | Compara el SHA-256 del sobre con el `ETag` y con el que declara el propio sobre |
| Android | `filesDir/cache/anuario.anu` | Además comprueba la identidad del servidor y la versión; escribe en un temporal y lo mueve de forma atómica: una descarga corrupta no borra la copia buena |

> El `.anu` es una caché **regenerable**, no una copia de seguridad.

### Copias y reinicio

```powershell
docker compose down          # para; conserva los volúmenes
docker compose down -v       # borra base, XML y medios (vuelve a sembrar al levantar)
```

---

## 5.3 Justificación del diseño

| Decisión | Por qué |
|---|---|
| **Hechos en PostgreSQL, narrativa en BaseX**, sin duplicar | El cliente señaló en el feedback que guardar el mismo personaje en dos bases obliga a decidir qué copia manda. Cada dato tiene un dueño; el XML solo repite cuatro datos de identidad como índice para XQuery, y solo los escribe la sincronización |
| **Objeto-relacional** en lugar de tablas auxiliares | Lo exige el pliego y, además, la base valida varita, ubicación y casa aunque el dato llegue por otro cliente |
| **BaseX** para la editorial | El texto narrativo es jerárquico (párrafos, citas, listas): encaja en un documento, se valida con XSD y se consulta con XQuery. Una base XML nativa cumple el requisito de persistencia y modificación de XML |
| **`JSONB` con el origen** | Procedencia: siempre se sabe qué dijo PotterDB y se pueden rellenar columnas nuevas desde él (las migraciones 003 y 004 lo hacen) |
| **Medios fuera de la base, por hash** | La base no crece con binarios, se deduplica sola y servir ficheros con `Range` es trivial |
| **Baja lógica** | Los hechos y la procedencia de la ficha se conservan y quedan auditables; solo se liberan los binarios, que son lo que ocupa espacio |
| **Migraciones al arrancar** | `initdb` solo actúa con el volumen vacío; las migraciones actualizan volúmenes que ya tienen datos |
| **MessagePack para la caché** | Binario compacto, estándar y legible desde Python, Java y Kotlin; la huella SHA-256 detecta corrupción. Se descartó la serialización nativa de Java porque solo la entiende Java |
| **CSV** | Formato universal para revisar el catálogo en una hoja de cálculo y reimportarlo |
| **Repositorios en memoria** | Misma interfaz (`Protocol`) que los reales: las pruebas y el modo demo no necesitan bases de datos |

---

## Siguiente

- [6 · Ejecución del proyecto](6-Ejecucion-del-proyecto)

[Volver al inicio](Home)
