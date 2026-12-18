# 03 · Instalación del cliente de escritorio

El cliente JavaFX es el **puesto de trabajo** del anuario: tabla con filtros, alta y edición de fichas, importación desde PotterDB, revisión de datos dudosos, informes PDF, CSV, caché sin conexión y edición editorial del XML. No guarda datos propios: todo pasa por la API.

---

## Antes de empezar

- JDK 21 instalado ([01 · Requisitos](01-Requisitos#4-escritorio-jdk-21)).
- Una API accesible: la tuya ([02](02-Instalacion-servidor)) o la desplegada (`https://anuario-api.tailcfa8c2.ts.net/api/v1`).
- Una cuenta del anuario (ADMIN o AUROR para editar).

---

## Paso 1 — Compilar, probar y medir cobertura

```powershell
cd <ruta-del-repositorio>\desktop
.\mvnw.cmd verify            # Linux/macOS: ./mvnw verify
```

La primera vez el wrapper descarga Maven 3.9.9 y las dependencias.

✅ Termina con `Tests run: 122, Failures: 0, Errors: 0, Skipped: 5`, `All coverage checks have been met.` y `BUILD SUCCESS`.

---

## Paso 2 — Generar el ejecutable (fat JAR)

```powershell
.\mvnw.cmd -DskipTests package     # o: .\mvnw.cmd jar:jar
```

| Sistema | Archivo generado |
|---|---|
| Windows | `desktop\target\anuario-desktop-win.jar` |
| Linux | `desktop/target/anuario-desktop-linux.jar` (el perfil `linux` se activa solo) |

Lleva dentro JavaFX con sus nativos, Jackson, JasperReports y las tipografías: no hay que instalar JavaFX aparte.

✅ El JAR pesa **unos 30 MB**. Si pesa pocos KB, la extensión `anuario-ciclo-jar` no se ha cargado: borra `~/.m2/repository/com/codeforge/anuario-ciclo-jar` y repite.

> `original-anuario-desktop-win.jar` (~1,8 MB) es el JAR sin dependencias: **no** se usa y se puede borrar.

---

## Paso 3 — Abrir la aplicación

```powershell
java -jar target\anuario-desktop-win.jar
```

En desarrollo, sin empaquetar: `.\mvnw.cmd javafx:run`.

✅ Aparece la pantalla de acceso con el escudo de CodeForge. El punto del pie se pone **verde** si la API responde.

![Pantalla de acceso del cliente de escritorio](img/escritorio-login.png)

> JavaFX avisa en la consola de que las clases vienen de un «módulo sin nombre». Es esperado y no afecta.

---

## Paso 4 — Configurar la conexión

Por defecto usa la API desplegada. Para usar tu servidor local, elige **una** de estas formas:

```powershell
# Propiedad de sistema
java "-Danuario.api=http://127.0.0.1:8000/api/v1" -jar target\anuario-desktop-win.jar

# Variable de entorno
$env:ANUARIO_API = "http://127.0.0.1:8000/api/v1"; .\mvnw.cmd javafx:run
```

O desde **Ajustes del servidor** en la pantalla de acceso:

![Diálogo de ajustes del servidor](img/escritorio-ajustes.png)

✅ El pie de la pantalla de acceso dice que la API responde (punto verde).

---

## Paso 5 — Primera prueba de extremo a extremo

1. Entra con `admin@anuario.local` / `Admin12345` (o tu cuenta).
2. Si el listado está vacío, pulsa **Importar**, busca `harry-potter` e importa.
3. Selecciona la ficha y pulsa **Editar ficha**: cambia el rol y guarda.
4. Pulsa `F5`.

✅ La ficha aparece en el listado con el cambio guardado, y `GET /api/v1/characters` en Swagger devuelve lo mismo.

---

## Estructura del cliente

```text
desktop/
  pom.xml                      dependencias, JaCoCo, Shade y perfiles win/linux
  mvnw, mvnw.cmd               wrapper de Maven
  .mvn/repositorio/            extensión anuario-ciclo-jar ya compilada
  herramientas/ciclo-jar/      código de la extensión
  src/main/java/com/codeforge/anuario/
    AnuarioApp, Lanzador       arranque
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

Las capturas de esta wiki salen de ese comando.

---

## Problemas típicos

| Síntoma | Causa | Solución |
|---|---|---|
| `java` no reconoce el JAR o pide JavaFX | JDK < 21 | Instala JDK 21 y comprueba `java -version` |
| El JAR pesa pocos KB | La extensión de Maven no cargó | Borra `~/.m2/repository/com/codeforge/anuario-ciclo-jar` y repite el Paso 2 |
| Punto granate en el acceso | API inaccesible o URL mal escrita | Revisa la URL (debe acabar en `/api/v1`) y `/health` en el navegador |
| «Usuario o contraseña incorrectos» | Cuenta inexistente en ese servidor | Usa una cuenta sembrada en su `.env` |
| En Linux no abre ventana | Faltan GTK 3 / fontconfig | `sudo apt install libgtk-3-0 fontconfig` |

Más en [11 · Problemas frecuentes](11-Problemas-frecuentes#3-cliente-de-escritorio).

---

## Siguiente paso

- Usar el cliente: [07 · Uso del cliente de escritorio](07-Uso-escritorio)
- Instalar Android: [04 · Instalación de Android](04-Instalacion-android)

[Volver al índice](Home)
