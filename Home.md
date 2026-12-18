# Anuario Digital de Hogwarts · Wiki del proyecto

Wiki del **Reto 3** del equipo **CodeForge**: un sistema que importa personajes de la API pública PotterDB, los normaliza y los guarda en un backend propio, y tres clientes —escritorio JavaFX, app Android y sala 3D en Unity— que los consultan y editan sobre los mismos datos.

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

---

## Contenido

| # | Apartado | Qué encontrarás |
|---|---|---|
| 1 | [Descripción del proyecto](1-Descripcion-del-proyecto) | Qué problema resuelve el sistema y su objetivo |
| 2 | [Arquitectura del sistema](2-Arquitectura-del-sistema) | Esquema general, explicación de cada parte y justificación de las decisiones técnicas |
| 3 | [Modelo de datos](3-Modelo-de-datos) | Entidades, relaciones y qué datos se almacenan y cuáles se calculan |
| 4 | [Backend](4-Backend) | Endpoints principales, flujo de funcionamiento, validaciones, eventos y métricas |
| 5 | [Persistencia de datos](5-Persistencia-de-datos) | Bases de datos utilizadas, cómo se guardan y recuperan los datos y por qué |
| 6 | [Ejecución del proyecto](6-Ejecucion-del-proyecto) | Requisitos, puesta en marcha desde cero y pasos para probarlo |
| 7 | [Demo funcional](7-Demo-funcional) | Explicación del funcionamiento, casos de uso y guion de la demo |
| 8 | [Problemas y mejoras](8-Problemas-y-mejoras) | Dificultades encontradas y qué mejoraríamos |
| 9 | [Conclusión](9-Conclusion) | Qué hemos aprendido y valoración técnica |

**Guías detalladas**

- Instalación: [6.1 Requisitos](6.1-Requisitos) · [6.2 Servidor](6.2-Instalacion-servidor) · [6.3 Escritorio (Windows y Linux)](6.3-Instalacion-escritorio) · [6.4 Android](6.4-Instalacion-android) · [6.5 Unity](6.5-Instalacion-unity) · [6.6 Verificación](6.6-Verificacion) · [6.7 Personalizar](6.7-Personalizar-servidor-y-cuentas)
- Uso: [7.1 API](7.1-Uso-API) · [7.2 Escritorio](7.2-Uso-escritorio) · [7.3 Android](7.3-Uso-android) · [7.4 Unity](7.4-Uso-unity)
- Soporte: [8.1 Problemas frecuentes](8.1-Problemas-frecuentes)
- Anexos: [A · Flujo de trabajo y CI](Anexo-A-Flujo-de-trabajo-y-CI) · [B · Diagramas UML](Anexo-B-Diagramas-UML) ([B.1 Backend](Anexo-B1-UML-Backend) · [B.2 Escritorio](Anexo-B2-UML-Escritorio) · [B.3 Android](Anexo-B3-UML-Android) · [B.4 Unity](Anexo-B4-UML-Unity))

---

## Empezar rápido

```bash
git clone https://github.com/dm2-ethazi/Reto3-CodeForge.git
cd Reto3-CodeForge/backend && cp .env.example .env && docker compose up -d --build
curl http://127.0.0.1:8000/health
```

Los tres clientes apuntan por defecto a la API desplegada (`https://anuario-api.tailcfa8c2.ts.net/api/v1`). Pasos completos en [6 · Ejecución del proyecto](6-Ejecucion-del-proyecto).

---

## Estado comprobado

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


---

## Convenciones

- Comandos en **PowerShell** para Windows y **bash** para Linux/macOS; cuando difieren se dan los dos.
- Lo que va entre `<>` se sustituye: `<IP_DEL_PC>`, `<id>`.
- Cada paso de las guías termina con una comprobación ✅.
- Las capturas y los diagramas del contrato están en `img/`; los diagramas Mermaid se dibujan directamente en GitHub.
