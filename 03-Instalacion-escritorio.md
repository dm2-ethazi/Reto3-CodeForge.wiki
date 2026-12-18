# 03 · Instalación del cliente de escritorio

El cliente JavaFX es el **puesto de trabajo** del anuario: tabla con filtros, alta y edición de fichas, importación desde PotterDB, revisión de datos dudosos, informes PDF, CSV, caché sin conexión y edición editorial del XML. No guarda datos propios: todo pasa por la API.

Se entrega como un **fat JAR** por sistema: un único archivo con la aplicación, JavaFX y sus librerías nativas, JasperReports y las tipografías. **No hace falta instalar JavaFX ni Maven**: basta con el JDK 21.

| Sistema | Ejecutable | Comprobado |
|---|---|---|
| Windows 10/11 | `desktop\target\anuario-desktop-win.jar` | Windows 11 + JDK 21 |
| Linux (x86-64) | `desktop/target/anuario-desktop-linux.jar` | Ubuntu 26.04 LTS + Temurin 21 (compilado desde el clon y ejecutado) |

Elige tu sistema:

- [Instalación en Windows](#a-instalación-en-windows)
- [Instalación en Linux](#b-instalación-en-linux)

---

## Antes de empezar

- Una API accesible: la tuya ([02](02-Instalacion-servidor)) o la desplegada (`https://anuario-api.tailcfa8c2.ts.net/api/v1`).
- Una cuenta del anuario (ADMIN o AUROR para editar).
- ~500 MB libres para las dependencias de Maven (solo al compilar).

---

## A. Instalación en Windows

Todos los comandos son de **PowerShell**.

### Paso A1 — Instalar el JDK 21 y Git

```powershell
winget install --id EclipseAdoptium.Temurin.21.JDK -e
winget install --id Git.Git -e
```

Cierra y abre PowerShell para que se actualice el `PATH`, y comprueba:

```powershell
java -version
git --version
```

✅ `openjdk version "21..."` (o superior) y `git version 2.x`.

Si `java -version` muestra otra versión, define `JAVA_HOME` para esta sesión:

```powershell
$env:JAVA_HOME = (Get-ChildItem "C:\Program Files\Eclipse Adoptium" -Directory | Where-Object Name -like "jdk-21*" | Select-Object -First 1).FullName
$env:Path = "$env:JAVA_HOME\bin;$env:Path"
java -version
```

### Paso A2 — Descargar el código

```powershell
cd $HOME\Documents
git clone https://github.com/dm2-ethazi/Reto3-CodeForge.git
cd Reto3-CodeForge\desktop
```

✅ La carpeta contiene `pom.xml`, `mvnw.cmd` y `src\`.

### Paso A3 — (Opcional) Ejecutar las pruebas

```powershell
.\mvnw.cmd verify
```

La primera vez el wrapper descarga Maven 3.9.9 y las dependencias (varios minutos).

✅ `Tests run: 122, Failures: 0, Errors: 0, Skipped: 5`, `All coverage checks have been met.` y `BUILD SUCCESS`.

### Paso A4 — Generar el ejecutable

```powershell
.\mvnw.cmd -DskipTests package
Get-Item target\anuario-desktop-win.jar | Select-Object Name, @{n='MB';e={[math]::Round($_.Length/1MB,1)}}
```

`.\mvnw.cmd jar:jar` también vale: la extensión `anuario-ciclo-jar` lo convierte en `package`.

✅ `anuario-desktop-win.jar` de **unos 30 MB**.

> Si pesa pocos KB, la extensión no se ha cargado: `Remove-Item -Recurse -Force "$HOME\.m2\repository\com\codeforge\anuario-ciclo-jar"` y repite.
> `original-anuario-desktop-win.jar` es el JAR sin dependencias: **no** se usa.

### Paso A5 — Abrir la aplicación

```powershell
java -jar target\anuario-desktop-win.jar
```

Contra tu servidor local:

```powershell
java "-Danuario.api=http://127.0.0.1:8000/api/v1" -jar target\anuario-desktop-win.jar
```

✅ Aparece la pantalla de acceso; el punto del pie se pone **verde** si la API responde.

![Pantalla de acceso en Windows](img/escritorio-login.png)

> La consola muestra `WARNING: Unsupported JavaFX configuration: classes were loaded from 'unnamed module'`. Es esperado y no afecta.

### Paso A6 — Instalarla con acceso directo

Copia el JAR a una carpeta fija y crea un acceso directo en el escritorio y en el menú Inicio:

```powershell
$destino = "$env:LOCALAPPDATA\AnuarioHogwarts"
New-Item -ItemType Directory -Force $destino | Out-Null
Copy-Item target\anuario-desktop-win.jar $destino

# javaw del JDK 21 (JAVA_HOME si está definido; si no, el del PATH)
$javaw = if ($env:JAVA_HOME) { "$env:JAVA_HOME\bin\javaw.exe" } else { (Get-Command javaw).Source }
& ($javaw -replace "javaw.exe$","java.exe") -version   # debe decir 21
$shell = New-Object -ComObject WScript.Shell
foreach ($lnk in "$([Environment]::GetFolderPath('Desktop'))\Anuario de Hogwarts.lnk",
                 "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Anuario de Hogwarts.lnk") {
    $s = $shell.CreateShortcut($lnk)
    $s.TargetPath = $javaw
    $s.Arguments = "-jar `"$destino\anuario-desktop-win.jar`""
    $s.WorkingDirectory = $destino
    $s.Save()
}
```

`javaw` abre la aplicación **sin** ventana de consola. Para apuntar a otro servidor desde el acceso directo, añade la propiedad delante: `$s.Arguments = "-Danuario.api=http://127.0.0.1:8000/api/v1 -jar ..."`.

✅ Aparece **Anuario de Hogwarts** en el escritorio y al buscar en Inicio.

### Paso A7 — Actualizar a una versión nueva

```powershell
cd $HOME\Documents\Reto3-CodeForge
git pull
cd desktop
.\mvnw.cmd -DskipTests package
Copy-Item target\anuario-desktop-win.jar "$env:LOCALAPPDATA\AnuarioHogwarts" -Force
```

### Paso A8 — Desinstalar

```powershell
Remove-Item -Recurse -Force "$env:LOCALAPPDATA\AnuarioHogwarts"
Remove-Item "$([Environment]::GetFolderPath('Desktop'))\Anuario de Hogwarts.lnk", "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Anuario de Hogwarts.lnk" -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force "$HOME\.anuario" -ErrorAction SilentlyContinue        # caché .anu
Remove-Item -Recurse "HKCU:\Software\JavaSoft\Prefs\com\codeforge" -ErrorAction SilentlyContinue   # idioma y servidor guardados
```

---

## B. Instalación en Linux

Comandos para **Debian/Ubuntu** (`apt`); al final hay equivalencias para Fedora y Arch. Probado en Ubuntu 26.04 LTS.

### Paso B1 — Instalar el JDK 21 y las librerías gráficas

```bash
sudo apt update
sudo apt install -y openjdk-21-jdk git unzip libgtk-3-0 fontconfig
```

- `libgtk-3-0` y `fontconfig` los necesita JavaFX para abrir ventanas y dibujar texto.
- `unzip` solo se usa para sacar el icono del lanzador (Paso B6).

```bash
java -version
git --version
```

✅ `openjdk version "21..."` y `git version 2.x`.

Si tienes varios JDK, elige el 21:

```bash
sudo update-alternatives --config java
```

| Distribución | Paquetes equivalentes |
|---|---|
| Fedora | `sudo dnf install java-21-openjdk-devel git unzip gtk3 fontconfig` |
| Arch / Manjaro | `sudo pacman -S jdk21-openjdk git unzip gtk3 fontconfig` |

### Paso B2 — Descargar el código

```bash
cd ~
git clone https://github.com/dm2-ethazi/Reto3-CodeForge.git
cd Reto3-CodeForge/desktop
ls -l mvnw
```

✅ `mvnw` aparece con permiso de ejecución (`-rwxr-xr-x`). Si no (por ejemplo, copiado desde Windows o un ZIP): `chmod +x mvnw`.

### Paso B3 — (Opcional) Ejecutar las pruebas

```bash
./mvnw verify
```

✅ `BUILD SUCCESS`.

> Sin entorno gráfico (servidor o SSH), las pruebas de lógica funcionan igual; las de capturas (`Captura*Test`) necesitan pantalla. Puedes simularla con `sudo apt install xvfb` y `xvfb-run ./mvnw verify`.

### Paso B4 — Generar el ejecutable

```bash
./mvnw -DskipTests package
ls -lh target/anuario-desktop-linux.jar
```

En Linux el perfil `linux` del `pom.xml` **se activa solo**: el JAR sale con los nativos de Linux.

✅ `anuario-desktop-linux.jar` de **unos 30 MB** (contiene 21 librerías `.so` y ninguna `.dll`).

### Paso B5 — Abrir la aplicación

```bash
java -jar target/anuario-desktop-linux.jar
```

Contra tu servidor local, y forzando el castellano si el sistema está en otro idioma:

```bash
java -Danuario.api=http://127.0.0.1:8000/api/v1 -Duser.language=es -jar target/anuario-desktop-linux.jar
```

✅ Aparece la pantalla de acceso.

![Pantalla de acceso en Ubuntu 26.04 (sistema en inglés)](img/escritorio-linux-ubuntu.png)

> La interfaz arranca en el idioma del sistema si es castellano, euskera o inglés. Si tu Linux está en inglés la verás así; cámbialo con los botones **ES · EU · EN** del anuario (se recuerda para siempre) o con `-Duser.language=es` (o `eu`). Una vez elegido un idioma con los botones, ese manda sobre `-Duser.language`.

### Paso B6 — Instalarla con lanzador en el menú

```bash
mkdir -p ~/.local/opt/anuario ~/.local/share/applications ~/.local/share/icons
cp target/anuario-desktop-linux.jar ~/.local/opt/anuario/

# Icono: el escudo de CodeForge que va dentro del JAR
unzip -p ~/.local/opt/anuario/anuario-desktop-linux.jar \
  com/codeforge/anuario/marca/logo-256.png > ~/.local/share/icons/anuario-hogwarts.png

cat > ~/.local/share/applications/anuario-hogwarts.desktop <<EOF
[Desktop Entry]
Type=Application
Name=Anuario Digital de Hogwarts
Comment=Cliente de escritorio del Reto 3 de CodeForge
Exec=java -jar $HOME/.local/opt/anuario/anuario-desktop-linux.jar
Icon=$HOME/.local/share/icons/anuario-hogwarts.png
Terminal=false
Categories=Education;
EOF

update-desktop-database ~/.local/share/applications 2>/dev/null || true
```

Para fijar otro servidor, cambia la línea `Exec`: `Exec=java -Danuario.api=http://127.0.0.1:8000/api/v1 -jar ...`.

✅ **Anuario Digital de Hogwarts** aparece en el menú de aplicaciones con el escudo. (`desktop-file-validate` da el archivo por válido.)

Opcional, un comando `anuario` en la terminal:

```bash
mkdir -p ~/.local/bin
printf '#!/bin/sh\nexec java -jar "$HOME/.local/opt/anuario/anuario-desktop-linux.jar" "$@"\n' > ~/.local/bin/anuario
chmod +x ~/.local/bin/anuario
```

### Paso B7 — Actualizar a una versión nueva

```bash
cd ~/Reto3-CodeForge && git pull
cd desktop && ./mvnw -DskipTests package
cp target/anuario-desktop-linux.jar ~/.local/opt/anuario/
```

### Paso B8 — Desinstalar

```bash
rm -rf ~/.local/opt/anuario
rm -f ~/.local/share/applications/anuario-hogwarts.desktop ~/.local/share/icons/anuario-hogwarts.png ~/.local/bin/anuario
rm -rf ~/.anuario                              # caché .anu
rm -rf ~/.java/.userPrefs/com/codeforge        # idioma y servidor guardados
```

---

## C. Compilar el JAR del otro sistema

JavaFX lleva sus nativos dentro de artefactos por plataforma (`win`, `linux`, `mac`), así que el JAR se genera para **un** sistema. Se puede forzar desde cualquiera:

```powershell
# Desde Windows, el JAR de Linux
.\mvnw.cmd -DskipTests "-Djavafx.platform=linux" package     # → target\anuario-desktop-linux.jar
```

```bash
# Desde Linux, el JAR de Windows
./mvnw -DskipTests -Djavafx.platform=win package             # → target/anuario-desktop-win.jar
```

✅ Comprobado: el JAR de Linux generado en Windows arranca en Ubuntu 26.04.

---

## D. Configurar la conexión

Por defecto usa la API desplegada. Para usar otra, elige **una** forma. Si hay varias, gana la de más arriba:

| Forma | Windows (PowerShell) | Linux |
|---|---|---|
| Propiedad de sistema | `java "-Danuario.api=URL" -jar ...` | `java -Danuario.api=URL -jar ...` |
| Variable de entorno | `$env:ANUARIO_API = "URL"` | `export ANUARIO_API=URL` |
| Desde la aplicación | **Ajustes del servidor** en la pantalla de acceso (se recuerda en las preferencias) | igual |

La URL termina en `/api/v1` (por ejemplo `http://127.0.0.1:8000/api/v1`).

![Diálogo de ajustes del servidor](img/escritorio-ajustes.png)

✅ El pie de la pantalla de acceso dice que la API responde (punto verde).

---

## E. Ejecutar en desarrollo (sin empaquetar)

```powershell
.\mvnw.cmd javafx:run          # Windows
```

```bash
./mvnw javafx:run              # Linux
```

Con otro servidor: añade `-Danuario.api=...` o define `ANUARIO_API` antes.

---

## F. Primera prueba de extremo a extremo

1. Entra con `admin@anuario.local` / `Admin12345` (o tu cuenta).
2. Si el listado está vacío, pulsa **Importar**, busca `harry-potter` e importa.
3. Selecciona la ficha y pulsa **Editar ficha**: cambia el rol y guarda.
4. Pulsa `F5`.

✅ La ficha aparece en el listado con el cambio guardado, y `GET /api/v1/characters` en Swagger devuelve lo mismo.

---

## Dónde guarda cosas la aplicación

| Qué | Windows | Linux |
|---|---|---|
| Caché `.anu` | `%USERPROFILE%\.anuario\anuario.anu` | `~/.anuario/anuario.anu` |
| Preferencias (idioma, servidor) | Registro: `HKCU\Software\JavaSoft\Prefs\com\codeforge\anuario` | `~/.java/.userPrefs/com/codeforge/anuario/` |
| Contraseña y token | **En ningún sitio**: solo en memoria | igual |

---

## Estructura del cliente

```text
desktop/
  pom.xml                      dependencias, JaCoCo, Shade y perfiles linux/macos
  mvnw, mvnw.cmd               wrapper de Maven (descarga Maven 3.9.9)
  .mvn/repositorio/            extensión anuario-ciclo-jar ya compilada
  herramientas/ciclo-jar/      código de la extensión
  src/main/java/com/codeforge/anuario/
    AnuarioApp, Lanzador       arranque (Lanzador es la Main-Class del JAR)
    config/                    ajustes y preferencias
    controlador/               13 pantallas y diálogos JavaFX
    modelo/                    records del contrato
    navegacion/                Navegacion y Dialogos
    servicio/                  ApiCliente, sesión, fichas, medios, informe, caché, editorial
    utiles/                    formato, avisos, iconos, fuentes, escala, I18n
  src/main/resources/com/codeforge/anuario/
    vista/      FXML (Scene Builder)     estilos/   CSS del contrato
    informes/   JRXML                    i18n/      es · eu · en
    marca/      escudo y sellos          fuentes/   Inter, Source Serif 4, JetBrains Mono
  src/test/java/               JUnit 5 y capturas
```

Diagrama de clases: [15 · Modelo UML](15-Modelo-UML#5-clases-del-cliente-de-escritorio-javafx).

---

## Ejecutar solo las pruebas o regenerar las capturas

```powershell
.\mvnw.cmd test
# Capturas reales de pantallas, diálogos e informe en target\capturas
.\mvnw.cmd test "-Dtest=Captura*Test" "-Danuario.captura=true"
# Ciclo completo contra la API viva (ANUARIO_API o la desplegada)
.\mvnw.cmd test "-Dtest=ComprobacionHito4Test" "-Danuario.real=true"
```

En Linux, lo mismo con `./mvnw` y sin comillas.

---

## Problemas típicos

| Síntoma | Sistema | Solución |
|---|---|---|
| `java` no se reconoce | Windows | Cierra y abre PowerShell tras instalar; o define `JAVA_HOME` (Paso A1) |
| `UnsupportedClassVersionError` | Ambos | JDK < 21: instala el 21 y comprueba `java -version` |
| El JAR pesa pocos KB | Ambos | Borra `~/.m2/repository/com/codeforge/anuario-ciclo-jar` y vuelve a empaquetar |
| `ClassNotFoundException` al abrir | Ambos | Abriste `original-anuario-desktop-*.jar`: usa el otro |
| `./mvnw: Permission denied` | Linux | `chmod +x mvnw` |
| `Unable to open DISPLAY` / no abre ventana | Linux | Necesitas sesión gráfica; por SSH usa `ssh -X` o `xvfb-run` |
| `libgtk-3.so.0: cannot open shared object file` | Linux | `sudo apt install libgtk-3-0 fontconfig` |
| Arranca en inglés | Linux | Botón **ES** o `-Duser.language=es` |
| Abriste el JAR de Windows en Linux (o al revés) | Ambos | Cada JAR lleva sus nativos: usa el de tu sistema o genera el otro (sección C) |
| Punto granate en el acceso | Ambos | URL mal escrita o API caída: abre `<URL sin /api/v1>/health` en el navegador |
| «Usuario o contraseña incorrectos» | Ambos | Cuenta inexistente en ese servidor |

Más en [11 · Problemas frecuentes](11-Problemas-frecuentes#3-cliente-de-escritorio).

---

## Siguiente paso

- Usar el cliente: [07 · Uso del cliente de escritorio](07-Uso-escritorio)
- Instalar Android: [04 · Instalación de Android](04-Instalacion-android)

[Volver al índice](Home)
