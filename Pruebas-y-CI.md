# Pruebas y CI

## Comandos por parte

| Parte | Comando | Qué comprueba |
| --- | --- | --- |
| Backend | `uv run --extra dev pytest --cov=app --cov-fail-under=80` (en `backend/`) | API, importación, normalizador, CSV, XML, medios, revisión, logs. Cobertura ≥ 80 %. |
| Backend | `ruff check .` · `mypy app` | Estilo y tipos. |
| Escritorio | `./mvnw verify` (en `desktop/`) | JUnit 5 + JaCoCo ≥ 80 % de líneas sobre modelo, servicios y utilidades. |
| Android | `.\gradlew.bat :app:testDebugUnitTest :app:detekt :app:lintDebug` | Tests JVM, Detekt 1.23.8 y Lint. |
| Android | `.\gradlew.bat :app:assembleDebugAndroidTest` + `adb shell am instrument …` | Tests instrumentados en dispositivo. |

### Backend

- La suite usa `TestClient` y los **repositorios en memoria**: no necesita PostgreSQL ni BaseX.
- Las pruebas de vídeo se saltan si el equipo no tiene `ffprobe`.
- Un test comprueba que ni la contraseña ni el token llegan al fichero de logs.

### Escritorio

La capa JavaFX (`AnuarioApp`, controladores, navegación) queda fuera de la cobertura porque
necesita servidor gráfico; se valida con capturas y revisión manual.

```bash
# Capturas de pantallas, diálogos e informe en target/capturas
./mvnw test -Dtest=CapturaAnuarioTest -Danuario.captura=true
./mvnw test -Dtest=CapturaInformeTest -Danuario.captura=true
# Ciclo completo contra la API viva
./mvnw test -Dtest=ComprobacionHito4Test -Danuario.real=true
```

### Android

| Test | Qué prueba |
| --- | --- |
| `ApiContractTest`, `DtoAndErrorsTest`, `HttpIntegrationTest` | Contrato con la API y errores |
| `CacheCodecTest`, `CacheRefreshTest`, `OfflineQueryTest` | Caché `.anu` y consulta offline |
| `MediaPolicyTest`, `StreamingFileBodyTest` | Validación y subida de medios |
| `SessionPolicyTest`, `RequestControllerTest` | Sesión y control de peticiones |
| `FeatureFlowTest` (instr.) | Permisos, autorretrato, vídeo, ubicación, sesión y recuperación offline con cámara virtual |
| `YearbookFlowTest` (instr.) | Sesión cifrada, paginación y reintento |
| `AppearanceSmokeTest`, `LoadingFeedbackTest` (instr.) | Temas claro/oscuro y feedback de carga |

## GitHub Actions

`.github/workflows/ci.yml` se ejecuta en cada **push** y **Pull Request**:

```mermaid
flowchart LR
    P[push / PR] --> B[Backend<br/>Python 3.12 · pytest<br/>cobertura ≥ 80 %]
    P --> D[Desktop<br/>JDK 21 · mvn verify<br/>JaCoCo ≥ 80 %]
    B --> AB[artefacto<br/>cobertura-backend]
    D --> AD[artefacto<br/>cobertura-desktop]
```

Si la cobertura baja del 80 % el job falla y el PR no se debería integrar.
