# App Android · Kotlin

**Carpeta:** `android/CodeForge/` · **Stack:** Kotlin, Navigation Component, ViewModel,
Retrofit/OkHttp, Paging 3, CameraX, EncryptedSharedPreferences · minSdk 26, targetSdk 37

## Para qué sirve

Es el cliente de **captura en movilidad**: consulta el catálogo y, con rol de editor, aporta
lo que solo un móvil puede dar: **autorretrato** con la cámara, **vídeo** de hasta 60 s y el
**lugar muggle favorito** por GPS. Además funciona **sin conexión** con la caché `.anu`.

## Cómo está hecho

Arquitectura **MVVM** con una sola `MainActivity` y fragments navegados con Navigation Component.

```text
com/codeforge/codeforge/
├── AnuarioApplication.kt   clientes, caché y eventos compartidos
├── MainActivity.kt
├── data/
│   ├── cache/        AnuCache, AnuCodec: instantáneas .anu e integridad
│   ├── common/       RequestController, ClientResult
│   ├── logging/      AppFileLogger (files/logs/codeforge.log)
│   ├── media/        MediaPolicy, LocalMedia, StreamingFileBody
│   ├── model/        CharacterDetail
│   ├── remote/       Api (Retrofit), ApiProblem
│   ├── repository/   CharacterRepository, CharacterPagingSource, MediaRepository
│   └── session/      SessionStorage (cifrada), AccountRole
└── ui/
    ├── auth/         LoginFragment + LoginViewModel
    ├── catalog/      YearbookFragment + YearbookViewModel + CharacterAdapter
    ├── detail/       DetailFragment + DetailViewModel + CharacterSheet
    ├── location/     LocationFragment + LocationViewModel
    ├── media/        PhotoFragment, VideoFragment, MediaDraftViewModel, DraftVideoPlayer
    ├── settings/     SettingsFragment + SettingsViewModel
    └── common/       componentes compartidos, LoadingStatusView
```

- La UI observa estados con corrutinas ligadas al ciclo de vida.
- `RequestController` conserva datos durante recargas y descarta resultados cancelados.
- El token se guarda con `EncryptedSharedPreferences` + Android Keystore. Un 401 cierra
  la sesión; un 403 la mantiene y muestra el error.
- Los vídeos se suben en **streaming** (`StreamingFileBody`), sin cargarlos en memoria.
- Recursos adaptados a orientación (`layout-land`), tablet (`layout-sw600dp`), tema oscuro
  (`values-night`) e idiomas `es`, `eu`, `en`.

Diagrama de clases: [[Modelo UML]] (sección 6).

---

## Guía de uso

### Compilar e instalar

Abre `android/CodeForge` en Android Studio y sincroniza Gradle, o desde PowerShell:

```powershell
cd android/CodeForge
.\gradlew.bat :app:assembleDebug
adb install -r .\app\build\outputs\apk\debug\app-debug.apk
```

APK: `app/build/outputs/apk/debug/app-debug.apk`.

### 1. Configurar el servidor

1. Abre **Configuración** (desde el acceso o el menú del anuario).
2. Escribe la URL del servidor y guarda:
   - Emulador con backend local: `http://10.0.2.2:8000/api/v1/`
   - Móvil en la misma red: `http://<IP-del-ordenador>:8000/api/v1/`
   - Si solo pones el origen, se añade `/api/v1/` solo.
3. Pulsa **Comprobar servidor** (consulta `/health`).

Cambiar de servidor cierra la sesión y separa la caché anterior. En Android 17 se pide el
permiso de red local cuando hace falta.

### 2. Iniciar sesión

Entra con una cuenta real del backend o consulta como **visitante**. No hay cuentas precargadas.

| Rol | En la app |
| --- | --- |
| VISITANTE | Solo consulta |
| AUROR / ADMIN | Consulta y edición (foto, vídeo, ubicación) |

### 3. Consultar el anuario

- Listado con miniaturas y **scroll infinito** (20 por página).
- **Búsqueda** por nombre y **filtro por casa**.
- Toca una ficha para ver nacimiento, especie, género, linaje, Patronus, animago, varita,
  biografía, citas, curiosidades, etiquetas, medios y ubicación.

### 4. Hacer un autorretrato

1. En la ficha → **Autorretrato**.
2. Concede el permiso de cámara cuando se pida.
3. Haz la foto con la cámara frontal (puedes repetir) o elígela con el **Photo Picker**.
4. Confirma para subir (JPEG/PNG/WebP, máx. 5 MiB).

### 5. Grabar un vídeo

1. En la ficha → **Vídeo**.
2. Concede cámara y micrófono.
3. Graba: el temporizador **para solo a los 60 s**. También puedes elegir un vídeo existente.
4. Previsualiza y sube (MP4, máx. 80 MB y 60 s). La barra muestra el progreso real.
5. El vídeo se reproduce en bucle con pausa, avance, tiempo y pantalla completa.

### 6. Guardar el lugar muggle

1. En la ficha → **Ubicación**.
2. Usa el **GPS** (preciso o aproximado, con la precisión visible) o escribe las coordenadas.
3. Escribe el **nombre** del lugar (obligatorio, máx. 100 caracteres) y guarda.

### 7. Usar sin conexión

La app descarga y verifica la instantánea `.anu` (SHA-256 + ETag) en
`filesDir/cache/anuario.anu`. Si la red falla o el servidor da 502/503/504:

- La búsqueda, los filtros y las fichas siguen funcionando con la copia local.
- Aparece un aviso con la fecha y si tiene más de 24 h.
- La edición y el vídeo remoto se desactivan.
- La app reintenta cada 15 s mientras el listado está visible.

Las escrituras **no** se encolan offline.

### 8. Apariencia

En **Configuración**: tema claro, oscuro o del sistema; idioma es / en / eu.

### 9. Obtener los logs del móvil

```powershell
adb exec-out run-as com.codeforge.codeforge cat files/logs/codeforge.log > codeforge.log
```

O con el Device Explorer de Android Studio. Máximo 512 KiB por archivo; el anterior se
guarda como `codeforge-previous.log`. No se registran credenciales.
