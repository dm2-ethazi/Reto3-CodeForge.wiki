# 07 · Uso del cliente de escritorio

Manual paso a paso del cliente JavaFX. Instalación en [03](03-Instalacion-escritorio).

---

## 1. Arrancar e iniciar sesión

```powershell
java -jar target\anuario-desktop-win.jar
```

![Pantalla de acceso](img/escritorio-login.png)

1. Escribe el **correo** y la **contraseña**. El ojo del campo muestra u oculta la clave.
2. Pulsa **Entrar** o `Intro`.
3. Mira el punto del pie: **oro parpadeante** mientras comprueba, **verde** si la API responde y **granate** si no hay conexión.

Si las credenciales no valen, aparece «Usuario o contraseña incorrectos» bajo el formulario. **Ajustes del servidor** cambia la URL de la API y `F1` abre la ayuda de teclado.

✅ Entras al anuario y la barra superior muestra tu correo y tu rol.

> La sesión vive **solo en memoria**: ni la contraseña ni el token se guardan en el equipo. Caduca a los 30 minutos y se descarta al cerrar.

---

## 2. La ventana

![Ventana principal del anuario con la ficha de Albus Dumbledore](img/escritorio-anuario.png)

| Zona | Qué hay |
|---|---|
| Barra superior | Buscador (`Ctrl+B`), idioma **ES · EU · EN**, recargar, ajustes, ayuda, usuario y **Cerrar sesión** |
| Izquierda · Filtros | **Casas** con el recuento y **Rol** con casillas. Se combinan con la búsqueda y se conservan al paginar |
| Centro · Listado | Foto, nombre y alias, casa, rol, lugar muggle y medios. **Ordenar**, **Importar**, **Nueva ficha** y paginación |
| Derecha · Expediente | Retrato, alias, varita, lugar, slug, perfil, nacimiento y ficha editorial. Botones **Subir foto**, **Vídeo**, **Ubicación**, **Editar ficha** y **Eliminar** |
| Pie | Estado de la API y accesos a **Editorial XML**, **Informes PDF**, **Exportar CSV** y **Caché .anu** |

Lo que tu rol no permite aparece **desactivado** con un aviso al pasar el ratón.

| Rol | Puede |
|---|---|
| Visitante | Consultar catálogo, fichas, informe y caché |
| Auror | Además, crear y editar fichas, ubicaciones, autorretratos y vídeos |
| Administración | Además, borrar, importar de PotterDB, revisar datos dudosos y editar el bloque editorial |

---

## 3. Buscar y filtrar

1. `Ctrl+B` y escribe un nombre, alias o lugar.
2. Elige una **casa** a la izquierda y marca uno o varios **roles**.
3. Cambia el **orden** (Nombre A–Z, etc.).
4. `F5` recarga; el pie del listado dice cuántas fichas hay y la hora de la última carga.

✅ El listado y los recuentos cambian con cada filtro.

---

## 4. Crear y editar fichas

![Formulario de edición de ficha](img/escritorio-editor-ficha.png)

**Crear:** **Nueva ficha** (`Ctrl+N`) → rellena **Nombre** (obligatorio), casa, rol, alias y varita → **Guardar ficha**.

**Editar:** selecciona la fila y pulsa **Editar ficha** (o `Intro`). Solo se envía lo que cambias (`PATCH`).

- El **slug** se deriva del nombre y no se edita.
- Los **alias** (máx. 10) se añaden escribiendo y pulsando `Intro`; la ✕ los quita.
- Si el servidor rechaza un valor, el campo culpable se marca en rojo con el mensaje de la API.

✅ «El cambio se publica al instante para el resto de clientes»: Android y Unity lo ven en su siguiente carga.

**Eliminar** (solo ADMIN) pide confirmación y hace una baja lógica.

---

## 5. Foto, vídeo y ubicación

![Diálogo de medios](img/escritorio-medios.png)

| Botón | Qué acepta |
|---|---|
| **Subir foto** | JPG, PNG o WebP de hasta 5 MiB. Sustituye al retrato importado |
| **Vídeo** | MP4 o WebM de hasta 60 MiB y 60 s |
| **Ubicación** | Latitud, longitud y nombre del lugar muggle favorito |

![Ficha con autorretrato](img/escritorio-anuario-autorretrato.png)

> El vídeo se sube y queda descrito en la ficha, pero **no** se reproduce dentro de la aplicación (sí en Android).

---

## 6. Importar de PotterDB y revisar datos dudosos (ADMIN)

![Diálogo de importación desde PotterDB](img/escritorio-importar.png)

1. Pulsa **Importar**.
2. Escribe un nombre o parte de él en **Búsqueda**; opcionalmente elige **Casa de destino** y **Máximo** (hasta 20).
3. Marca **Sobrescribir lo editado** solo si quieres que PotterDB pise los cambios hechos a mano.
4. **Buscar e importar**. Si hay varias coincidencias, elige una en la lista y pulsa **Importar la elegida**.
5. El resumen dice cuántas fichas se han importado, actualizado, conservado o reutilizado.
6. Si hay valores dudosos, **Revisar datos dudosos** abre la revisión: **Normalizar** (acepta la propuesta o el valor que escribas) o **No normalizar** (lo deja fuera).

✅ La ficha nueva aparece en el listado y, si tenía imagen en PotterDB, con su retrato.

---

## 7. Informes PDF y CSV

**Informes PDF** (pie) muestra los recuentos de `/informes/anuario` con barras por casa y exporta:

- **PDF** compuesto en el propio cliente con JasperReports: membrete de CodeForge, tabla por casa y rol, cifras del material y **galería de retratos** (hasta 40 fichas del listado filtrado, en 4 columnas; una ficha sin foto muestra «Sin foto»).
- **CSV** del listado con los filtros activos.

**Exportar CSV** (pie) descarga el catálogo completo desde `/export/csv`.

---

## 8. Caché sin conexión

![Diálogo de la caché .anu](img/escritorio-cache.png)

1. Pie → **Caché .anu**.
2. **Descargar** guarda el sobre en `~/.anuario/anuario.anu` (o **Guardar como…** en otra ruta).
3. **Comprobar copia** verifica la huella SHA-256 contra el `ETag` y contra la del propio sobre.

✅ El diálogo muestra «Copia local verificada» con la fecha de los datos y la lista de fichas.

---

## 9. Editorial XML (ADMIN)

![Ficha editorial dentro del expediente](img/escritorio-anuario-editorial.png)

1. Selecciona una ficha y pulsa **Editorial XML** en el pie.
2. Edita **Biografía**, **Citas**, **Curiosidades** y **Etiquetas**.
3. Guarda.

![Diálogo del editor editorial](img/escritorio-editorial.png)

El guardado va con `If-Match`. Si otra persona lo cambió mientras editabas, se **bloquea** en vez de pisar su trabajo: recarga y vuelve a aplicar tus cambios.

---

## 10. Idioma y teclado

**ES · EU · EN** en la barra superior. Arranca en el idioma del sistema si es uno de los tres y recuerda la elección.

| Atajo | Acción |
|---|---|
| `Ctrl+B` | Ir al buscador |
| `Ctrl+N` | Nueva ficha |
| `Intro` | Editar la ficha seleccionada |
| `F5` | Recargar el listado |
| `F1` | Ayuda de teclado |
| `Esc` | Cerrar el diálogo |
| `Tab` / `Mayús+Tab` | Recorrer los controles |

Accesibilidad: anillo de foco de 2 px en Oro Snitch (`#D9B25F`), nombre y rol accesibles en cada control, contraste entre 4,5:1 y 12,6:1, el color nunca es el único mensaje y el texto sigue el tamaño del sistema (forzable con `-Danuario.texto=1.25`, máximo 1,6).

---

## 11. Errores frecuentes y qué hacer

| Mensaje / síntoma | Qué hacer |
|---|---|
| Punto granate en el pie | La API no responde: comprueba la URL en **Ajustes del servidor** |
| Botón desactivado | Tu rol no lo permite: lee el aviso al pasar el ratón |
| Las peticiones empiezan a fallar tras un rato | El token caduca a los 30 min: cierra sesión y vuelve a entrar |
| Campo en rojo al guardar | Corrige el valor según el mensaje de la API |
| Editorial bloqueada al guardar | Otra persona la cambió: recarga antes de guardar |
| Foto WebP sale como «Sin foto» en el PDF | Java no lee WebP: sube JPG o PNG |

---

## 12. Casos de uso

```mermaid
flowchart LR
    V((Visitante))
    A((Auror))
    AD((Admin))
    subgraph Escritorio
        C1[Buscar y filtrar el anuario]
        C2[Ver expediente]
        C3[Descargar y comprobar caché .anu]
        C4[Ver informe y exportar PDF / CSV]
        C5[Crear y editar ficha]
        C6[Subir foto y vídeo]
        C7[Guardar ubicación]
        C8[Eliminar ficha]
        C9[Importar de PotterDB]
        C10[Revisar datos dudosos]
        C11[Editar ficha editorial XML]
    end
    V --> C1 & C2 & C3 & C4
    A --> C5 & C6 & C7
    AD --> C8 & C9 & C10 & C11
    A -. hereda .-> V
    AD -. hereda .-> A
```

Maqueta del contrato que sigue la ventana:

![Wireframe del cliente de escritorio](img/12-wireframe-escritorio.png)

---

## Siguiente paso

- [08 · Uso de la app Android](08-Uso-android)

[Volver al índice](Home)
