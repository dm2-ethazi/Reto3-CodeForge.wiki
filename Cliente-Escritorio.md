# Cliente de escritorio · JavaFX

**Carpeta:** `desktop/` · **Stack:** Java 21, JavaFX 21, FXML, Jackson, JasperReports, Maven

## Para qué sirve

Es el **puesto de trabajo** del anuario: consulta y edita el catálogo contra la API, importa
de PotterDB, revisa datos dudosos, genera el informe PDF con JasperReports, exporta CSV,
guarda una copia sin conexión (`.anu`) y edita el bloque editorial de BaseX.

No guarda datos propios ni habla con ninguna base de datos: todo pasa por la API.

## Cómo está hecho

```
AnuarioApp ─▶ Navegacion ─▶ controlador/ (FXML) ─▶ servicio/ ─▶ ApiCliente ─▶ API REST
                 │                 │                   │
                 └─ Dialogos       └─ utiles/           └─ modelo/ (records del contrato)
```

| Paquete | Responsabilidad |
| --- | --- |
| `AnuarioApp`, `Lanzador` | Arranque. `Lanzador` permite ejecutar el fat JAR por classpath. Carga tipografías, idioma, cliente HTTP e icono. |
| `navegacion/` | `Navegacion` cambia acceso ↔ anuario en una escena; `Dialogos` abre modales con cabecera y estilo comunes. |
| `controlador/` | Un controlador por vista FXML (13 vistas). Solo pinta y reacciona. |
| `servicio/` | Sesión, fichas, medios, informe, caché y editorial. `ApiCliente` es el único que habla HTTP. |
| `modelo/` | Records inmutables del contrato. Los errores llegan como `ErrorApi`. |
| `config/` | Ajustes del cliente y preferencias del usuario. |
| `utiles/` | Formato, avisos, iconos SVG, fuentes, escala tipográfica, `I18n`. |
| `resources/.../vista` | FXML editables en Scene Builder. |
| `resources/.../informes` | Plantillas JRXML (informe y galería de retratos). |
| `resources/.../i18n` | Castellano, euskera e inglés. |

**Decisiones:** cada llamada a la API y cada PDF corre en un `Task` de JavaFX (la interfaz
nunca se bloquea); el servidor tiene la última palabra en permisos; la sesión vive solo en
memoria (ni contraseña ni token en disco); proyecto no modular para que el mismo código
funcione con `javafx:run` y con el fat JAR.

Diagrama de clases: [[Modelo UML]] (sección 5).

---

## Guía de uso

### Instalar y abrir

Requisito: **JDK 21+** (en Linux, además GTK 3 y fontconfig). Maven no hace falta: va el wrapper.

```bash
cd desktop
./mvnw -DskipTests package             # Windows: .\mvnw.cmd -DskipTests package
java -jar target/anuario-desktop-win.jar     # Linux: anuario-desktop-linux.jar
```

El JAR correcto pesa ~30 MB. Si pesa pocos KB, borra
`~/.m2/repository/com/codeforge/anuario-ciclo-jar` y vuelve a empaquetar.

En desarrollo: `./mvnw javafx:run`.

### Cambiar el servidor

Por defecto usa la API desplegada. Para usar otra:

```bash
./mvnw javafx:run -Danuario.api=http://127.0.0.1:8000/api/v1
ANUARIO_API=http://127.0.0.1:8000/api/v1 ./mvnw javafx:run
java -Danuario.api=http://127.0.0.1:8000/api/v1 -jar target/anuario-desktop-win.jar
```

O desde **Ajustes del servidor** en la pantalla de acceso.

### 1. Acceso

1. Escribe **correo** y **contraseña** (el ojo muestra/oculta la clave).
2. Pulsa **Entrar** o `Intro`.
3. El punto del pie indica el estado de la API: oro parpadeante (comprobando), verde (responde), granate (sin conexión).

La sesión caduca a los 30 minutos y se descarta al cerrar la ventana.

### 2. El anuario (ventana principal)

| Zona | Qué hay |
| --- | --- |
| **Filtros** (izquierda) | Casa y rol, combinables. |
| **Listado** (centro) | Fichas con foto, nombre, casa, rol y lugar muggle. Buscador (`Ctrl+B`) por nombre, alias o descripción; orden; paginación. `F5` recarga. |
| **Ficha** (derecha) | Retrato, datos, varita, ubicación, medios y editorial. |

Lo que tu rol no permite aparece desactivado con un aviso al pasar el ratón.

### 3. Crear y editar fichas (AUROR, ADMIN)

- **Nueva ficha** (`Ctrl+N`): el slug se deriva del nombre; los alias se añaden con `Intro`.
- **Editar ficha** (o `Intro` sobre una fila): solo se envía lo que cambia (`PATCH`).
- Los errores del servidor marcan en rojo el campo culpable.
- **Ubicación:** latitud, longitud y nombre del lugar muggle.
- **Autorretrato / Vídeo:** imagen JPG/PNG/WebP ≤ 5 MiB; vídeo MP4/WebM ≤ 60 MiB y 60 s.
- **Eliminar** (ADMIN) pide confirmación.

### 4. Importar de PotterDB y revisar (ADMIN)

1. **Importar** → busca por nombre o slug (máx. 20 por búsqueda).
2. Si hay varias coincidencias, elige el candidato.
3. El resumen dice cuántas se han importado, actualizado, conservado o reutilizado.
4. Si hay valores dudosos, el diálogo **Revisión** permite `Normalizar` o `No normalizar`.

### 5. Informes

**Informes** muestra recuentos por casa con barras y exporta:

- **PDF** (JasperReports): membrete, tabla por casa y rol, cifras de material y **galería de
  retratos** (hasta 40 fichas del listado filtrado, 4 columnas).
- **CSV** del listado con los filtros activos.

### 6. Caché sin conexión

**Caché `.anu`** descarga el catálogo en `~/.anuario/anuario.anu`, comprueba el SHA-256
contra el `ETag` y el propio sobre, e indica la fecha de los datos y si está al día.

### 7. Editorial XML (ADMIN)

Edita párrafos y etiquetas del documento en BaseX. Se envía con `If-Match`: si otra persona
lo cambió, el guardado se bloquea en lugar de pisar su trabajo.

### 8. Idioma

Botones **ES · EU · EN** en la barra superior. Se recuerda en las preferencias.

### Atajos de teclado

| Atajo | Acción |
| --- | --- |
| `Ctrl+B` | Ir a la búsqueda |
| `Ctrl+N` | Nueva ficha |
| `Intro` | Editar la ficha seleccionada |
| `F5` | Recargar listado |
| `F1` | Ayuda de teclado |
| `Esc` | Cerrar diálogo |

Accesibilidad: foco visible de 2 px en Oro Snitch, roles y textos accesibles en cada control,
contraste 4,5:1–12,6:1, tamaño de texto del sistema (forzable con `-Danuario.texto=1.25`, máx. 1,6).

### Limitaciones conocidas

- El vídeo se sube pero no se reproduce dentro de la aplicación.
- La galería del PDF incluye como mucho 40 fichas; las fotos WebP salen como «Sin foto».
- El JAR de Linux se ha comprobado por contenido, no ejecutado en un escritorio Linux real.
