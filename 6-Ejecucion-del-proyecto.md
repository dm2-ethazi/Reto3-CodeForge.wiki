# 6 · Ejecución del proyecto

Cómo poner en marcha **todo el sistema desde cero** en un equipo nuevo y comprobar que funciona. Esta página es el resumen; cada apartado tiene su guía detallada con todos los comandos.

| Guía detallada | Contenido |
|---|---|
| [6.1 · Requisitos](6.1-Requisitos) | Herramientas y versiones, con comandos para comprobarlas |
| [6.2 · Instalación del servidor](6.2-Instalacion-servidor) | Docker Compose o modo memoria, Swagger, carga de datos |
| [6.3 · Instalación del escritorio](6.3-Instalacion-escritorio) | **Windows y Linux**: JDK, compilación, accesos directos, actualizar y desinstalar |
| [6.4 · Instalación de Android](6.4-Instalacion-android) | SDK, APK, servidor desde el emulador o el móvil |
| [6.5 · Instalación de Unity](6.5-Instalacion-unity) | Abrir la escena y generar el ejecutable |
| [6.6 · Verificación paso a paso](6.6-Verificacion) | Lista de comprobación de cada apartado y entre clientes |
| [6.7 · Personalizar el servidor y las cuentas](6.7-Personalizar-servidor-y-cuentas) | Cambiar URL, secreto JWT y cuentas |

---

## 6.1 Requisitos necesarios

| Para | Necesitas | Versión |
|---|---|---|
| Todo | Git | reciente |
| Servidor | Docker Desktop (Windows/macOS) o Docker Engine + `compose` (Linux) | Compose v2 |
| Escritorio | JDK (Maven va incluido con `mvnw`) | 21 |
| Escritorio en Linux | `libgtk-3-0` y `fontconfig` | — |
| Android | Android Studio con SDK y `adb`; móvil Android 8.0+ o emulador | SDK 37 |
| Unity | Unity Hub y editor | 6000.3.24f1 |
| Red | Puertos 8000 (API), 5432 (PostgreSQL), 1984 (BaseX) libres; el móvil en la misma red que el servidor | — |

> **Sin servidor propio:** los tres clientes apuntan por defecto a la API desplegada `https://anuario-api.tailcfa8c2.ts.net/api/v1`. Puedes empezar directamente por el paso 3.

---

## 6.2 Cómo ejecutar el sistema desde cero

### Paso 1 — Clonar

```bash
git clone https://github.com/dm2-ethazi/Reto3-CodeForge.git
cd Reto3-CodeForge
```

### Paso 2 — Servidor

```bash
cd backend
cp .env.example .env                 # PowerShell: Copy-Item .env.example .env
docker compose up -d --build
curl http://127.0.0.1:8000/health
docker compose exec api python -m app.volcado 5     # carga 5 páginas de PotterDB
cd ..
```

✅ `/health` responde `"estado":"ok"` con `"persistencia":"postgresql"` y `"xml":"basex"`. Swagger en <http://127.0.0.1:8000/docs>.

### Paso 3 — Escritorio

**Windows (PowerShell)**

```powershell
cd desktop
.\mvnw.cmd -DskipTests package
java "-Danuario.api=http://127.0.0.1:8000/api/v1" -jar target\anuario-desktop-win.jar
```

**Linux**

```bash
cd desktop
./mvnw -DskipTests package
java -Danuario.api=http://127.0.0.1:8000/api/v1 -jar target/anuario-desktop-linux.jar
```

✅ Pantalla de acceso con el punto **verde**. Entra con `admin@anuario.local` / `Admin12345`.

### Paso 4 — Android

```powershell
cd android\CodeForge
.\gradlew.bat :app:assembleDebug
adb install -r .\app\build\outputs\apk\debug\app-debug.apk
```

En la app: **Configuración** → `http://10.0.2.2:8000/api/v1/` (emulador) o `http://<IP_DEL_PC>:8000/api/v1/` (móvil) → **Guardar servidor** → **Comprobar servidor**.

✅ Inicia sesión con `auror@anuario.local` / `Auror12345` y ves el anuario.

### Paso 5 — Unity

1. Unity Hub → **Add project from disk** → carpeta `unity/` → abrir con 6000.3.24f1.
2. Abre `Assets/Scenes/ZonaPrincipal.unity`.
3. Para usar tu servidor: en el componente **Api Anuario**, cambia **Url Base** a `http://127.0.0.1:8000/api/v1`.
4. Pulsa **Play** → **Empezar**.

✅ Al pulsar `E` frente a un retrato se abre su ficha con datos de la API.

---

## 6.3 Pasos claros para probarlo

### Pruebas automáticas

| Apartado | Comando | Resultado comprobado (18/12/2026) |
|---|---|---|
| Backend | `cd backend` → `uv run --extra dev pytest --cov=app --cov-fail-under=80` | **171 pruebas** en verde, **84,62 %** de cobertura |
| Escritorio | `cd desktop` → `./mvnw verify` | **122 pruebas** (5 omitidas), **84,86 %** de cobertura, `BUILD SUCCESS` |
| Android | `cd android/CodeForge` → `./gradlew :app:testDebugUnitTest :app:detekt :app:lintDebug` | 40 pruebas JVM + análisis estático |
| CI | Pestaña **Actions** de GitHub | Backend y escritorio en cada push y PR |

### Prueba manual en cinco minutos

1. **Escritorio (ADMIN):** **Importar** → busca `hermione` → importa.
2. **Android (AUROR):** abre Hermione → **Autorretrato muggle** → saca una foto → **Confirmar y subir foto**.
3. **Android:** **Lugar muggle favorito** → **Usar mi ubicación** → nombre → **Guardar lugar**.
4. **Escritorio:** `F5` → la fila muestra la foto y el lugar.
5. **Escritorio:** **Informes PDF** → genera el PDF → la foto aparece en la galería.
6. **Android:** activa el **modo avión** → el anuario sigue funcionando con aviso de fecha.

✅ Si los seis pasos salen, los datos están centralizados y la caché funciona. Lista completa por apartado: [6.6 · Verificación](6.6-Verificacion).

---

## Siguiente

- [7 · Demo funcional](7-Demo-funcional)

[Volver al inicio](Home)
