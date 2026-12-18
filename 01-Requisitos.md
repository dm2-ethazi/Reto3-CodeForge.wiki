# 01 · Requisitos y comprobación del entorno

Antes de instalar nada, comprueba que tienes las herramientas de cada apartado. No hace falta instalarlo todo: si solo vas a usar el escritorio contra la API pública, te basta con el JDK.

---

## 1. Resumen por apartado

| Apartado | Herramientas | Versión de referencia |
|---|---|---|
| Común | Git | cualquiera reciente |
| Servidor (Docker) | Docker Desktop (Windows/macOS) o Docker Engine + plugin `compose` (Linux) | Compose v2 |
| Servidor (sin Docker) | Python + `uv` o `pip` | Python 3.12 |
| Escritorio | JDK | 21 LTS (Temurin 21 de referencia). Maven **no** hace falta: va el wrapper `mvnw` (3.9.9) |
| Android | Android Studio, SDK, `adb` | SDK 37, Gradle 9.5.0, AGP 9.3.3, JBR de Android Studio |
| Unity | Unity Hub + editor | Unity **6000.3.24f1** (6.3 LTS) con el módulo de Windows Build Support |
| Vídeo (opcional) | `ffmpeg` y `ffprobe` | Solo si ejecutas el backend **sin** Docker y quieres subir vídeos |

> Si solo quieres probar los clientes, puedes usar la API desplegada en
> `https://anuario-api.tailcfa8c2.ts.net/api/v1` y saltarte el servidor.

---

## 2. Instalar Git

```powershell
winget install --id Git.Git -e
git --version
```

✅ Debe mostrar `git version 2.x`.

---

## 3. Servidor: Docker (recomendado)

1. Instala **Docker Desktop**: <https://www.docker.com/products/docker-desktop/>.
2. Ábrelo y espera a que el motor esté en **verde**.
3. Comprueba:

```powershell
docker --version
docker compose version
```

✅ Debe mostrar `Docker version 2x.x` y `Docker Compose version v2.x`.

> En Windows Docker usa WSL2. Si no arranca, ejecuta `wsl --update` y reinicia Docker Desktop.

### Sin Docker (opcional)

```powershell
winget install --id astral-sh.uv -e
uv --version
uv python install 3.12
```

✅ `uv 0.x` y Python 3.12 disponible.

---

## 4. Escritorio: JDK 21

```powershell
winget install --id EclipseAdoptium.Temurin.21.JDK -e
java -version
```

✅ Debe mostrar `openjdk version "21..."` (o superior).

En **Linux** además: `sudo apt install libgtk-3-0 fontconfig`.

---

## 5. Android: Android Studio, SDK 37 y adb

1. Instala **Android Studio** (incluye su propio JDK, el JBR).
2. En **SDK Manager** instala **Android SDK Platform 37** y **Platform-Tools**.
3. Añade `platform-tools` al `PATH` para usar `adb` desde la terminal.

```powershell
adb version
adb devices
```

✅ `Android Debug Bridge version 1.0.x` y, con el móvil conectado y la depuración USB activa, una línea `XXXXXXXX  device`.

---

## 6. Unity: Hub y editor 6000.3.24f1

1. Instala **Unity Hub**: <https://unity.com/download>.
2. En **Installs → Install Editor → Archive**, instala **6000.3.24f1** (versión exacta de `unity/ProjectSettings/ProjectVersion.txt`).
3. Añade el módulo **Windows Build Support** si vas a generar el ejecutable.

✅ El editor 6000.3.24f1 aparece en **Installs**.

---

## 7. Comprobación en bloque

```powershell
git --version
docker compose version
java -version
adb version
```

✅ Las cuatro órdenes responden sin error (las que correspondan a lo que vayas a usar).

---

## 8. Clonar el repositorio

```powershell
git clone https://github.com/dm2-ethazi/Reto3-CodeForge.git
cd Reto3-CodeForge
git branch -a
```

✅ Ves las ramas `main`, `Develop` y `feature/*`.

---

## 9. Espacio y tiempo

| Apartado | Espacio aproximado | Primera vez |
|---|---|---|
| Servidor (imágenes Docker + volúmenes) | 2–3 GB | 5–10 min |
| Escritorio (dependencias Maven + JAR) | ~500 MB | 5 min |
| Android (SDK + Gradle) | 6–10 GB | 20–30 min |
| Unity (editor + Library) | 10–15 GB | 20–40 min |

---

## 10. Siguiente paso

- [02 · Instalación del servidor](02-Instalacion-servidor)

[Volver al índice](Home)
