# Anuario Digital de Hogwarts · Wiki del proyecto

Bienvenido a la wiki de **CodeForge**, el proyecto del **Reto 3**: el **Anuario Digital de Hogwarts**. Equipo: **Alain, Aitor y Koldo**.

Aquí está todo lo necesario para **instalar, arrancar y usar cada apartado** del repositorio siguiendo pasos concretos, con el resultado que debes ver en cada uno. Si sigues las páginas en orden, puedes replicar el proyecto completo en otro ordenador.

> Las capturas y los diagramas del contrato están en `img/`. Los diagramas en Mermaid se dibujan directamente en GitHub.

---

## Cómo está montado el proyecto

```mermaid
flowchart LR
    subgraph Clientes
        JFX["🖥️ Escritorio JavaFX 21<br/>CRUD · informes PDF · CSV · editorial"]
        AND["📱 App Android (Kotlin)<br/>foto · vídeo · GPS · sin conexión"]
        UNI["🏰 Unity 6.3 (C#)<br/>sala 3D · retratos · hechizos"]
    end

    subgraph Backend["⚙️ Backend FastAPI · /api/v1 (Docker)"]
        API["routers/<br/>contrato HTTP + roles JWT"]
        SRV["servicios/<br/>normalización · validación · reglas"]
        REP["repos/<br/>SQL · XQuery · ficheros"]
        API --> SRV --> REP
    end

    POTTER[("🌐 PotterDB<br/>API pública JSON")]
    PG[("🐘 PostgreSQL 16<br/>objeto-relacional<br/>fuente de verdad")]
    BX[("📄 BaseX<br/>XML nativo<br/>ficha editorial")]
    FS[("💾 Disco<br/>imágenes · vídeos<br/>CSV · .anu · logs")]

    JFX -- "HTTP + JWT" --> API
    AND -- "HTTP + JWT" --> API
    UNI -- "HTTP (lectura)" --> API

    SRV -- "importación bajo demanda" --> POTTER
    REP --> PG
    REP --> BX
    REP --> FS

    API -. "caché .anu (MessagePack)" .-> JFX
    API -. "caché .anu" .-> AND
```

Detalle de capas, recorrido del dato y secuencias: [14 · Arquitectura](14-Arquitectura). Diagramas UML: [15 · Modelo UML](15-Modelo-UML).

---

## 1. Qué compone el proyecto

Un backend propio importa los personajes de la API pública [PotterDB](https://potterdb.com/), los normaliza y los guarda en cinco formatos (JSON de origen, PostgreSQL, XML en BaseX, CSV y un binario MessagePack). Tres clientes los consultan y los editan:

| Apartado | Carpeta | Tecnología | ¿Usa la API? | Qué hace |
|---|---|---|---|---|
| Servidor / API | `backend/` | Python 3.12 + FastAPI + PostgreSQL 16 + BaseX + Docker | — | Importa, normaliza y valida; guarda fichas, XML editorial y medios; genera CSV, caché `.anu` e informes |
| Cliente de escritorio | `desktop/` | Java 21 + JavaFX 21 + JasperReports | Sí, HTTP + JWT | Puesto de trabajo: CRUD, importación, revisión, editorial XML, PDF, CSV, caché |
| App Android | `android/CodeForge/` | Kotlin + CameraX + Retrofit | Sí, HTTP + JWT | Autorretrato, vídeo ≤ 60 s, lugar muggle por GPS y consulta sin conexión |
| Sala 3D | `unity/` | Unity 6.3 (6000.3.24f1) + C# + URP | Sí, solo lectura | Sala en primera persona con retratos que muestran la ficha de la API, NPCs y hechizos |
| Calidad | `.github/workflows/` | GitHub Actions | No | Tests y cobertura mínima del 80 % del backend y del escritorio |

La regla de oro del proyecto: **ningún cliente habla con PostgreSQL, BaseX ni PotterDB**. Todo pasa por la API, que decide permisos, valida y elige dónde leer y escribir. Así, una foto subida desde el móvil se ve al instante en el escritorio y en la sala 3D.

| Escritorio · Anuario | Escritorio · Edición |
|---|---|
| ![Ventana principal del anuario](img/escritorio-anuario.png) | ![Formulario de edición de ficha](img/escritorio-editor-ficha.png) |
| Filtros, listado y expediente | Solo se envía lo que cambia |

Más capturas: [07 · Uso del escritorio](07-Uso-escritorio).

---

## 2. Ruta recomendada (primer día)

Sigue este orden. Cada paso enlaza a su página con los comandos exactos.

| # | Paso | Página | Tiempo orientativo |
|---|---|---|---|
| 1 | Instalar las herramientas y comprobar versiones | [01 · Requisitos](01-Requisitos) | 20–60 min (descargas) |
| 2 | Levantar el servidor con Docker y cargar personajes | [02 · Instalación del servidor](02-Instalacion-servidor) | 10–15 min |
| 3 | Compilar y abrir el cliente de escritorio | [03 · Instalación del escritorio](03-Instalacion-escritorio) | 10 min |
| 4 | Compilar e instalar la app Android | [04 · Instalación de Android](04-Instalacion-android) | 20–30 min |
| 5 | Abrir la sala 3D en Unity y generar el ejecutable | [05 · Instalación de Unity](05-Instalacion-unity) | 20–40 min |
| 6 | Recorrer la demo de extremo a extremo | [10 · Verificación y demo](10-Verificacion-y-demo) | 15 min |

**Si solo quieres ver algo funcionando ya:** la API desplegada responde en `https://anuario-api.tailcfa8c2.ts.net/health` y los tres clientes ya apuntan a ella por defecto. Puedes saltar a [03 · Instalación del escritorio](03-Instalacion-escritorio).

---

## 3. Índice completo

### Instalación

- [01 · Requisitos y comprobación del entorno](01-Requisitos)
- [02 · Instalación del servidor (API)](02-Instalacion-servidor)
- [03 · Instalación del cliente de escritorio](03-Instalacion-escritorio)
- [04 · Instalación de la app Android](04-Instalacion-android)
- [05 · Instalación de la sala 3D (Unity)](05-Instalacion-unity)

### Uso

- [06 · Uso de la API (servidor)](06-Uso-servidor)
- [07 · Uso del cliente de escritorio](07-Uso-escritorio)
- [08 · Uso de la app Android](08-Uso-android)
- [09 · Uso de la sala 3D (Unity)](09-Uso-unity)

### Verificación, soporte y mantenimiento

- [10 · Verificación y guion de la demo](10-Verificacion-y-demo)
- [11 · Problemas frecuentes](11-Problemas-frecuentes)
- [12 · Personalizar el servidor y las cuentas](12-Personalizar-servidor-y-cuentas)
- [13 · Flujo de trabajo y CI](13-Flujo-de-trabajo-y-CI)

### Diseño

- [14 · Arquitectura](14-Arquitectura) — capas, recorrido del dato, roles y diagramas de secuencia
- [15 · Modelo UML](15-Modelo-UML) — despliegue, dominio, entidad-relación, clases de cada apartado y casos de uso

### Documentación original del repositorio

La wiki resume y ordena estos manuales; si algo no aparece aquí, la fuente es:

- `README.MD` (raíz) — visión general, diagrama y puesta en marcha.
- `backend/README.md` — API, capas, modelo objeto-relacional, variables y endpoints.
- `desktop/README.md` — cliente JavaFX, manual de uso, diseño y accesibilidad.
- `android/CodeForge/README.md` — app Android, servidor, sin conexión y pruebas.
- `unity/README.md` — sala 3D, hechizos, menús y controles.

---

## 4. Estado comprobado

Datos verificados al escribir esta wiki (18 de diciembre de 2026, commit `fbafd1b`, igual en `main` y `Develop`):

| Elemento | Estado |
|---|---|
| API desplegada | `GET https://anuario-api.tailcfa8c2.ts.net/health` → `{"estado":"ok","version":"0.1.0","entorno":"demo","dependencias":{"persistencia":"postgresql","xml":"basex","ffprobe":true}}` |
| Backend en local | `pytest --cov=app --cov-fail-under=80` → **171 pruebas, 0 fallos, 84,62 % de cobertura** |
| Cliente de escritorio | `mvnw verify` → **122 pruebas, 0 fallos (5 omitidas), cobertura 84,86 %** (908 de 1070 líneas); `BUILD SUCCESS` |
| Escritorio en Linux | Clonado y compilado en Ubuntu 26.04 LTS con Temurin 21 → `anuario-desktop-linux.jar` (21 `.so`); arranca con `libgtk-3-0` y `fontconfig` |
| Capturas del escritorio | `Captura*Test` → 4 pruebas en verde; las imágenes de esta wiki salen de ahí |
| App Android | `versionName 1.0`, `minSdk 26`, `targetSdk 37`; 40 pruebas JVM y 13 instrumentadas (no ejecutadas al escribir la wiki) |
| Sala 3D | Unity **6000.3.24f1**; escena `ZonaPrincipal.unity` |

> Los ejecutables (`desktop/target/`, APK, builds de Unity) **no se versionan**: se regeneran con las instrucciones de esta wiki.

---

## 5. Convenciones de esta wiki

- Los comandos están en **PowerShell** salvo que se indique `Linux/macOS`.
- Sustituye lo que va entre `<>`: `<IP_DEL_PC>`, `<id>`, `<ruta-del-repositorio>`.
- Cada paso termina con una **comprobación** (✅) que dice qué debes ver. Si no lo ves, ve a [Problemas frecuentes](11-Problemas-frecuentes) antes de continuar.
- Las rutas de la API se escriben relativas a `/api/v1` salvo `/health`.

---

## 6. Seguridad: lo que nunca se publica

- El **secreto JWT** y las **claves de las cuentas** viven solo en `backend/.env`, que no se versiona. En el repositorio solo está `.env.example`.
- Las cuentas de la demo (`admin@anuario.local`, `auror@anuario.local`) son **públicas**: cámbialas antes de exponer el servidor ([12](12-Personalizar-servidor-y-cuentas)).
- Las contraseñas se guardan con **Argon2id** y los logs enmascaran `authorization`, `clave` y `token` (un test lo comprueba).
- El escritorio **no** guarda ni contraseña ni token en disco; Android guarda el token **cifrado** con Android Keystore.
- La app Android permite HTTP en claro para la red local de la demo. Fuera de ella, usa HTTPS.
