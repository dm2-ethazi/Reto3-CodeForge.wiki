# Anexo A · Flujo de trabajo y CI

---

## 1. Ramas

```mermaid
gitGraph
    commit id: "inicio"
    branch Develop
    checkout Develop
    branch feature/backend
    commit id: "feat(backend)"
    checkout Develop
    merge feature/backend
    branch feature/desktop
    commit id: "feat(desktop)"
    checkout Develop
    merge feature/desktop
    branch feature/android
    commit id: "feat(android)"
    checkout Develop
    merge feature/android
    checkout main
    merge Develop id: "entrega"
```

| Rama | Para qué |
|---|---|
| `main` | Estable, lo que se entrega |
| `Develop` | Integración de las partes |
| `feature/backend` · `feature/desktop` · `feature/android` · `feature/unity` | Trabajo de cada apartado |

Todo entra por **Pull Request**: `feature/* → Develop → main`.

---

## 2. Mensajes de commit

El historial sigue *Conventional Commits* con el apartado como ámbito, en castellano:

```text
feat(backend): logs también en datos/logs/backend.log con rotación diaria
fix(desktop): jar:jar empaqueta el JAR completo
fix(android): prevent duplicate camera and play video drafts
docs(backend): docstrings en todo el código
test(android): …
ci: …
```

| Tipo | Uso |
|---|---|
| `feat` | Funcionalidad nueva |
| `fix` | Corrección |
| `docs` | Documentación |
| `test` | Pruebas |
| `ci` | Pipeline |

---

## 3. Integración continua (GitHub Actions)

Fichero: `.github/workflows/ci.yml` (workflow **CI**).

**Cuándo se ejecuta:** en cada `push` y `pull_request` a `main`, `Develop`, `feature/backend`, `feature/desktop` y `feature/unity`, y a mano (`workflow_dispatch`). Una ejecución nueva en la misma rama cancela la anterior.

```mermaid
flowchart LR
    P[push / PR] --> B["backend<br/>Python 3.12 · pytest<br/>cobertura ≥ 80 %"]
    P --> D["desktop<br/>JDK 21 · mvn verify<br/>JaCoCo ≥ 80 %"]
    B --> AB[(artefacto<br/>cobertura-backend)]
    D --> AD[(artefacto<br/>cobertura-desktop)]
```

### Job `backend` — «Backend · cobertura mínima 80 %»

1. Prepara Python 3.12.
2. Instala dependencias.
3. `pytest` con `--cov-fail-under=80` (**bloqueante**).
4. Publica el informe de cobertura como artefacto.

### Job `desktop` — «Desktop · cobertura mínima 80 %»

1. Prepara JDK 21.
2. `mvn -B -ntp verify` (JUnit 5 + JaCoCo).
3. Lee `target/site/jacoco/jacoco.csv` y **falla si las líneas cubiertas bajan del 80 %** (la capa JavaFX queda fuera de la medida).
4. Publica el informe como artefacto.

> Android y Unity **no** están en el CI: Android se verifica en local con `testDebugUnitTest`, `detekt` y `lintDebug`; Unity, en el editor. La rama `feature/android` tampoco dispara el workflow: sus cambios se validan al abrir el PR a `Develop`.

---

## 4. Ejecutar lo mismo en local

```powershell
# Backend
cd backend
uv run --extra dev pytest --cov=app --cov-fail-under=80
uv run --extra dev ruff check .
uv run --extra dev mypy app

# Escritorio
cd ..\desktop
.\mvnw.cmd verify

# Android
cd ..\android\CodeForge
.\gradlew.bat :app:testDebugUnitTest :app:detekt :app:lintDebug
```

---

## 5. Pruebas por apartado

| Apartado | Qué cubren |
|---|---|
| Backend (`tests/`) | API, auth y roles, importación y normalizador, revisión, CSV, XML, medios, caché, logs (incluido que no se filtren credenciales), repositorio PostgreSQL. Usa repositorios en memoria |
| Escritorio (`src/test/java`) | Modelo, servicios (con servidor HTTP de prueba), utilidades, i18n, FXML; capturas opcionales; ciclo contra la API real opcional |
| Android `test/` | Contrato de la API, DTO y errores, caché y codec, refresco y consulta offline, política de medios, streaming, sesión, control de peticiones |
| Android `androidTest/` | `FeatureFlowTest` (cámara virtual), `YearbookFlowTest`, `AppearanceSmokeTest`, `LoadingFeedbackTest` |

---

## 6. Pull requests

1. Rama desde `Develop`: `git switch -c feature/<apartado> origin/Develop` (o la `feature/*` existente).
2. Commits pequeños con el formato del punto 2.
3. `git push` y PR hacia `Develop`.
4. Espera el **CI en verde**.
5. Revisión de otro miembro del equipo y *merge*.
6. Para entregar: PR `Develop → main`.

---

## 7. Lo que nunca se sube

- `backend/.env`, `android/CodeForge/local.properties` y cualquier credencial.
- `desktop/target/`, `app/build/`, `unity/Library/`, builds y APK.
- `backend/datos/` (medios, logs, exportaciones).

---

## 8. Antes de cada commit

- [ ] Las pruebas del apartado pasan en local.
- [ ] `git status` no muestra `.env`, builds ni datos.
- [ ] El mensaje sigue `tipo(apartado): descripción`.
- [ ] Si cambia el contrato de la API, se actualizan los clientes **y** esta wiki.

[Volver al inicio](Home)
