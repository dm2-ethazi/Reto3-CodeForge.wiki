# Puesta en marcha

Arranque de todo el sistema en un equipo nuevo, en orden.

## Requisitos

| Parte | Necesitas |
| --- | --- |
| Backend | Docker con Compose v2 |
| Escritorio | JDK 21 |
| Android | Android Studio (SDK 37) o `adb` + emulador/móvil |
| Unity | Unity Hub + Unity 6.3 LTS |

## 1. Backend

```powershell
git clone https://github.com/dm2-ethazi/Reto3-CodeForge.git
cd Reto3-CodeForge/backend
Copy-Item .env.example .env       # Linux/macOS: cp .env.example .env
docker compose up -d --build
curl http://127.0.0.1:8000/health
```

Swagger en `http://127.0.0.1:8000/docs`. Detalles: [[Backend API]].

## 2. Cargar datos

Con el ADMIN, importa fichas desde el escritorio (**Importar**) o desde la terminal:

```bash
docker compose exec api python -m app.volcado 5   # cinco páginas de PotterDB
```

## 3. Escritorio

```powershell
cd ../desktop
.\mvnw.cmd -DskipTests package
java "-Danuario.api=http://127.0.0.1:8000/api/v1" -jar target/anuario-desktop-win.jar
```

Detalles: [[Cliente Escritorio]].

## 4. Android

```powershell
cd ../android/CodeForge
.\gradlew.bat :app:assembleDebug
adb install -r .\app\build\outputs\apk\debug\app-debug.apk
```

En **Configuración → Servidor**: `http://10.0.2.2:8000/api/v1/` (emulador) o
`http://<IP-del-ordenador>:8000/api/v1/` (móvil en la misma red; permite el puerto en el
cortafuegos). Detalles: [[App Android]].

## 5. Unity

Abre `unity/` con Unity 6.3, carga `Assets/Scenes/ZonaPrincipal.unity` y pulsa **Play**.
Detalles: [[Unity 3D]].

## Comprobación rápida de extremo a extremo

1. Desde Android (AUROR) sube un autorretrato a una ficha.
2. En el escritorio pulsa `F5`: la ficha muestra el autorretrato.
3. En el escritorio genera el **PDF**: aparece en la galería de retratos.
