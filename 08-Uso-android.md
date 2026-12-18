# 08 · Uso de la app Android

Manual paso a paso de la app. Instalación en [04](04-Instalacion-android).

---

## 1. Abrir la app y configurar el servidor

1. Abre **CodeForge** desde el cajón de apps.
2. La primera vez, entra en **Configuración**, escribe la URL del servidor (tabla en [04 · Paso 4](04-Instalacion-android#paso-4--configurar-el-servidor)) y pulsa **Guardar servidor**.
3. Pulsa **Comprobar servidor**.

✅ La comprobación de `/health` sale correcta.

> Cambiar de servidor **cierra la sesión** y separa la caché del servidor anterior.

---

## 2. Iniciar sesión o entrar como visitante

- **Con cuenta:** correo y contraseña de una cuenta del backend. El formulario empieza vacío: no hay cuentas precargadas.
- **Consultar como visitante:** solo lectura.

| Rol | En la app |
|---|---|
| VISITANTE | Consulta el anuario y las fichas |
| AUROR / ADMIN | Además, autorretrato, vídeo y lugar muggle |

El token se guarda **cifrado** (EncryptedSharedPreferences + Android Keystore) y caduca. Un `401` cierra la sesión; un `403` la mantiene y muestra el error.

---

## 3. El anuario

- Lista con miniaturas y **scroll infinito** (20 fichas por página).
- **Búsqueda** por nombre (icono de lupa).
- **Filtro por casa**: cada casa se distingue con su punto y su franja de color.
- **Recargar** y **Reintentar** si algo falla. Estados claros de carga, vacío y error.
- Menú → **Configuración**.

✅ Al tocar una ficha se abre su detalle.

---

## 4. La ficha

Muestra nacimiento, especie, género, linaje, Patronus, animago, varita, biografía, citas, curiosidades, etiquetas, medios y ubicación. **Los campos que no existen no se inventan**: simplemente no aparecen.

Desde aquí, con rol de editor: **Autorretrato muggle**, **Vídeo de presentación** y **Lugar muggle favorito**.

---

## 5. Autorretrato

1. Ficha → **Autorretrato muggle**.
2. Concede el permiso de **cámara** cuando se pida (se pide en el momento, no al instalar).
3. **Sacar foto** con la cámara frontal. **Volver a hacer la foto** si no te gusta.
4. O **Elegir foto de la galería** (Photo Picker del sistema).
5. **Confirmar y subir foto**.

Reglas: JPEG, PNG o WebP, máximo **5 MiB** y dimensiones válidas.

✅ Al volver, la ficha muestra el autorretrato. El escritorio lo ve al recargar.

---

## 6. Vídeo de presentación

1. Ficha → **Vídeo de presentación**.
2. Concede **cámara** y **micrófono**.
3. **Grabar vídeo**: el temporizador **para solo a los 60 segundos**. **Volver a grabar el vídeo** si hace falta, o **Elegir vídeo de la galería**.
4. Revisa la vista previa y pulsa **Confirmar y subir vídeo**. La barra muestra el **progreso real**; **Cancelar** interrumpe la subida.

Reglas: MP4, máximo **80 MB** y **60 s** (comprobado en el móvil con `MediaMetadataRetriever` y otra vez en el servidor). La subida va en **streaming**: no carga el vídeo entero en memoria.

**Reproducción:** en bucle, con pausa, avance, tiempo y pantalla completa.

> Los borradores son privados y se borran al descartarlos. Nunca se suben solos.

---

## 7. Lugar muggle favorito

1. Ficha → **Lugar muggle favorito**.
2. Pulsa **Usar mi ubicación** (GPS preciso o aproximado, se muestra la precisión) o **Escribir coordenadas** a mano.
3. Escribe el **nombre** del lugar (obligatorio, máximo 100 caracteres).
4. **Guardar lugar**.

Las coordenadas se validan (latitud −90…90, longitud −180…180). El GPS se para al salir de la pantalla y **no** se pide ubicación en segundo plano.

✅ La ficha muestra el lugar; en el escritorio aparece en la columna **Lugar muggle**.

---

## 8. Sin conexión

Mientras hay red, la app descarga la instantánea `.anu` y la verifica (identidad del servidor, versión, SHA-256 interno y ETag). Se escribe de forma atómica: una descarga corrupta **no** borra la copia buena.

Si falla la red o el servidor responde `502/503/504`:

- Búsqueda, filtros y fichas siguen funcionando con la copia local.
- Un aviso indica la **fecha** de los datos y si tienen **más de 24 h**.
- La edición y el vídeo remoto se **desactivan**; las imágenes que falten se sustituyen por una de reserva.
- Mientras el listado está visible, la app **reintenta cada 15 s** y vuelve sola al servidor.

Las escrituras **no** se encolan offline. Sin una instantánea válida se muestra el error: nunca datos inventados.

---

## 9. Apariencia e idioma

**Configuración → Tema:** claro, oscuro o **Según el sistema**. **Idioma:** español, euskera o inglés.

La app usa la paleta del escritorio (cabeceras azul noche, fondo pergamino, botones bronce, foco dorado), texto escalable, objetivos táctiles de 48 dp y etiquetas para lectores de pantalla. Se adapta a horizontal y a tablet.

---

## 10. Registros

La app escribe en `files/logs/codeforge.log` (máximo 512 KiB; el anterior queda como `codeforge-previous.log`). No registra credenciales ni contenido de peticiones.

```powershell
adb exec-out run-as com.codeforge.codeforge cat files/logs/codeforge.log > codeforge.log
```

---

## 11. Problemas típicos

| Síntoma | Qué hacer |
|---|---|
| «Comprobar servidor» falla | Mira que la URL sea accesible **desde el móvil** (no `127.0.0.1`); abre el puerto en el cortafuegos del PC |
| Botones de edición desactivados | Entraste como visitante, sin red o el servidor no está sano |
| El vídeo se rechaza | Pasa de 60 s o de 80 MB, o no es MP4 |
| Aviso de datos antiguos | Estás usando la caché: recupera la red y pulsa **Reintentar** |

---

## 12. Casos de uso

```mermaid
flowchart LR
    V((Visitante))
    A((Auror))
    subgraph Android
        C1[Consultar el anuario]
        C2[Buscar y filtrar por casa]
        C3[Ver ficha]
        C4[Consultar sin conexión]
        C5[Hacer autorretrato]
        C6[Grabar vídeo ≤ 60 s]
        C7[Guardar lugar muggle por GPS]
        C8[Configurar servidor, tema e idioma]
    end
    V --> C1 & C2 & C3 & C4 & C8
    A --> C5 & C6 & C7
    A -. hereda .-> V
```

Maqueta del contrato de la app:

![Wireframe de la app móvil](img/13-wireframe-movil.png)

Secuencias del contrato para el multimedia y el GPS:

| Subida de medios | Lugar muggle por GPS |
|---|---|
| ![Secuencia multimedia](img/07-secuencia-multimedia.png) | ![Secuencia GPS](img/08-secuencia-gps.png) |

---

## Siguiente paso

- [09 · Uso de la sala 3D](09-Uso-unity)

[Volver al índice](Home)
