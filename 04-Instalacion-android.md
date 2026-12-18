# 04 · Instalación de la app Android

La app Kotlin es el cliente de **captura en movilidad**: consulta el anuario y, con rol de editor, sube **autorretratos**, **vídeos** de hasta 60 s y el **lugar muggle** por GPS. Funciona **sin conexión** con la caché `.anu`.

---

## Antes de empezar

- Android Studio con **SDK 37** y `adb` ([01 · Requisitos](01-Requisitos#5-android-android-studio-sdk-37-y-adb)).
- Un móvil con **Android 8.0 o superior** (minSdk 26) y la depuración USB activa, o un emulador.
- Una API accesible **desde el dispositivo** (ver [02 · Acceso desde otros dispositivos](02-Instalacion-servidor#acceso-desde-otros-dispositivos)).

---

## Paso 1 — Abrir el proyecto

**Opción A (Android Studio):** **File → Open** → `android/CodeForge` → espera a que termine **Gradle Sync**.

**Opción B (terminal):** el `local.properties` con la ruta del SDK lo crea Android Studio; si compilas sin abrirlo, créalo a mano:

```properties
sdk.dir=C\:\\Users\\<usuario>\\AppData\\Local\\Android\\Sdk
```

`local.properties` **no se versiona**.

✅ Gradle Sync termina sin errores.

---

## Paso 2 — Compilar y ejecutar las pruebas

```powershell
cd <ruta-del-repositorio>\android\CodeForge
.\gradlew.bat :app:assembleDebug :app:testDebugUnitTest :app:detekt :app:lintDebug
```

- `testDebugUnitTest`: pruebas JVM (contrato de la API, caché, medios, sesión, peticiones).
- `detekt`: análisis estático (Detekt 1.23.8, sin baseline).
- `lintDebug`: Lint de Android.

Informes en `app/build/reports/`.

✅ `BUILD SUCCESSFUL`.

---

## Paso 3 — Instalar en el móvil

```powershell
adb devices
adb install -r .\app\build\outputs\apk\debug\app-debug.apk
```

✅ `Success`. El icono del escudo de CodeForge aparece en el cajón de apps.

### En un emulador

Crea un dispositivo en **Device Manager** (API 26 o superior), arráncalo y usa el mismo `adb install`. Desde el emulador, tu PC es `10.0.2.2`.

---

## Paso 4 — Configurar el servidor

La app no trae cuentas ni contraseñas. La URL inicial es la API desplegada (`SessionStorage.DEFAULT_URL`).

1. Abre la app → **Configuración**.
2. Escribe la URL del servidor y guarda:

| Dónde está la API | URL |
|---|---|
| API desplegada | `https://anuario-api.tailcfa8c2.ts.net/api/v1/` |
| Tu PC, desde el emulador | `http://10.0.2.2:8000/api/v1/` |
| Tu PC, desde un móvil en la misma red | `http://<IP_DEL_PC>:8000/api/v1/` |

Si solo escribes el origen (`http://10.0.2.2:8000`), se añade `/api/v1/` solo. No se admiten credenciales, parámetros ni fragmentos en la URL.

3. Pulsa **Comprobar servidor**.

✅ La comprobación de `/health` sale correcta.

> En Android 17 se pide el permiso de **red local** al usar una IP privada. Si lo deniegas, la app lo explica y ofrece ir a Ajustes.

---

## Paso 5 — Primera comprobación

1. Inicia sesión con `auror@anuario.local` / `Auror12345` (o consulta como visitante).
2. El anuario carga las fichas con miniaturas.
3. Abre una ficha.

✅ Ves los datos de la ficha. Si el servidor no responde, la app usa la caché `.anu` y lo avisa con la fecha.

---

## Cómo está organizada

```text
android/CodeForge/app/src/main/java/com/codeforge/codeforge/
├── AnuarioApplication.kt   clientes, caché y eventos compartidos
├── MainActivity.kt         única Activity (Navigation Component)
├── data/
│   ├── cache/        AnuCache, AnuCodec (instantánea .anu)
│   ├── common/       RequestController, ClientResult
│   ├── logging/      AppFileLogger
│   ├── media/        MediaPolicy, LocalMedia, StreamingFileBody
│   ├── model/        CharacterDetail
│   ├── remote/       Api (Retrofit), ApiProblem
│   ├── repository/   CharacterRepository, CharacterPagingSource, MediaRepository
│   └── session/      SessionStorage (cifrada), AccountRole
└── ui/
    ├── auth/  catalog/  detail/  location/  media/  settings/  common/
```

Cada pantalla tiene su `Fragment` y su `ViewModel` (MVVM). Recursos para horizontal (`layout-land`), tablet (`layout-sw600dp`), tema oscuro (`values-night`) e idiomas `es`, `eu`, `en`.

Diagrama de clases: [15 · Modelo UML](15-Modelo-UML#6-clases-de-la-app-android-mvvm).

---

## Pruebas instrumentadas (opcional)

```powershell
.\gradlew.bat :app:assembleDebugAndroidTest
adb install -r app\build\outputs\apk\androidTest\debug\app-debug-androidTest.apk
adb shell am instrument -w -r -e class com.codeforge.codeforge.FeatureFlowTest com.codeforge.codeforge.test/androidx.test.runner.AndroidJUnitRunner
```

`FeatureFlowTest` usa cámara virtual y HTTP simulado (permisos, autorretrato, vídeo, ubicación, sesión y modo offline).

---

## Problemas típicos

| Síntoma | Causa | Solución |
|---|---|---|
| `SDK location not found` | Falta `local.properties` | Ábrelo en Android Studio o crea el archivo (Paso 1) |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | Hay otra firma instalada | `adb uninstall com.codeforge.codeforge` y reinstala |
| «Comprobar servidor» falla con IP local | Cortafuegos del PC o permiso de red local | Abre el puerto 8000 en red privada y concede el permiso |
| Funciona en el PC pero no en el móvil | `127.0.0.1` es el propio móvil | Usa la IP del PC o `10.0.2.2` en el emulador |

Más en [11 · Problemas frecuentes](11-Problemas-frecuentes#4-android).

---

## Siguiente paso

- Usar la app: [08 · Uso de la app Android](08-Uso-android)
- Instalar Unity: [05 · Instalación de Unity](05-Instalacion-unity)

[Volver al índice](Home)
