# 10 · Verificación y guion de la demo

Recorrido completo para comprobar que **todo** funciona junto, y guion de 10 minutos para la presentación. Cada bloque dice el tiempo orientativo.

---

## 0. Preparación (5 min)

- [ ] Servidor arriba: `docker compose ps` con los tres contenedores en `running`.
- [ ] `/health` con `"persistencia":"postgresql"` y `"xml":"basex"`.
- [ ] Hay fichas: `GET /api/v1/characters` con `total > 0` (si no, [02 · Paso 6](02-Instalacion-servidor#paso-6--cargar-personajes)).
- [ ] Escritorio, móvil y Unity apuntan **al mismo servidor**.
- [ ] Móvil cargado, con la app instalada y cámara/micrófono disponibles.
- [ ] Un vídeo de prueba de menos de 60 s en el móvil (por si falla la grabación en directo).

---

## 1. Servidor (10 min)

| # | Prueba | Resultado esperado |
|---|---|---|
| 1.1 | `curl.exe http://127.0.0.1:8000/health` | `{"estado":"ok",…}` |
| 1.2 | `POST /auth/token` con la cuenta ADMIN | `access_token` y `rol: "ADMIN"` |
| 1.3 | `POST /auth/token` con una clave mala | `401 NO_AUTENTICADO` |
| 1.4 | `DELETE /characters/{id}` con el token AUROR | `403 SIN_PERMISO` |
| 1.5 | `POST /import/potterdb` `{"slug":"hermione-granger"}` | `importados: 1` o `reutilizados: 1` y `personajeId` |
| 1.6 | `GET /reviews?estado=PENDIENTE` | Lista (puede estar vacía) |
| 1.7 | `GET /xml/characters/hermione-granger` | Documento XML con identidad y editorial |
| 1.8 | `GET /cache/anu/estado` | `version`, `total` y `sha256` |
| 1.9 | Abrir `/docs` | Swagger con todas las rutas |

Ejemplos exactos en [06 · Uso de la API](06-Uso-servidor).

---

## 2. Datos compartidos entre clientes (10 min)

Es la prueba clave del proyecto: **un dato capturado en un cliente se ve al instante en los otros**.

| # | Acción | Dónde se comprueba | Esperado |
|---|---|---|---|
| 2.1 | Android (AUROR): autorretrato a una ficha | Escritorio → `F5` | La fila muestra la foto nueva |
| 2.2 | Android: lugar muggle por GPS | Escritorio → columna **Lugar muggle** | Nombre y coordenadas |
| 2.3 | Android: vídeo de 10–20 s | Escritorio → expediente | El vídeo aparece en **Medios** |
| 2.4 | Escritorio: editar el rol de un personaje con retrato en la sala | Unity → pulsar `E` en su retrato | Rol nuevo |
| 2.5 | Escritorio (ADMIN): editar la biografía en **Editorial XML** | Android → ficha | Biografía nueva |
| 2.6 | Escritorio: **Informes PDF** → PDF | PDF generado | El autorretrato de 2.1 sale en la galería |

---

## 3. Escritorio (5 min)

- [ ] Login correcto e incorrecto.
- [ ] Filtros de casa y rol + búsqueda combinados.
- [ ] Nueva ficha, editar y eliminar (ADMIN).
- [ ] Botones desactivados al entrar como AUROR (Eliminar, Importar, Editorial).
- [ ] Importar con varias coincidencias → elegir candidato.
- [ ] Caché `.anu`: **Descargar** y **Comprobar copia** → «Copia local verificada».
- [ ] Cambiar a **EU** y a **EN**.

---

## 4. Android (10 min)

- [ ] **Comprobar servidor** correcto.
- [ ] Login y **Consultar como visitante** (sin botones de edición).
- [ ] Scroll infinito y filtro por casa.
- [ ] Autorretrato con cámara y desde la galería.
- [ ] Vídeo: la grabación se corta sola a los 60 s.
- [ ] Lugar muggle con **Usar mi ubicación**.
- [ ] **Modo avión**: el anuario sigue funcionando con aviso de fecha y edición desactivada; al quitarlo vuelve solo (≤ 15 s).
- [ ] Tema oscuro e idioma euskera.

---

## 5. Unity (10 min)

- [ ] **Empezar** desde el menú de inicio.
- [ ] Movimiento, correr y saltar.
- [ ] `E` en tres retratos distintos: fichas con datos de la API.
- [ ] Diálogo completo con un NPC (`E` + `N`).
- [ ] **Revelio** → **Accio** → cuadro recuperado.
- [ ] **Lumos** encender/apagar.
- [ ] `Esc` → pausa con los retratos congelados → **Continuar**.

---

## 6. Calidad del repositorio (5 min)

```powershell
cd backend;  uv run --extra dev pytest --cov=app --cov-fail-under=80
cd ..\desktop; .\mvnw.cmd verify
cd ..\android\CodeForge; .\gradlew.bat :app:testDebugUnitTest :app:detekt :app:lintDebug
```

- [ ] Las tres órdenes terminan en verde (cifras de referencia en [Home · Estado comprobado](Home#4-estado-comprobado)).
- [ ] La pestaña **Actions** de GitHub muestra el último `CI` en verde.

---

## 7. Guion de la demo (10 minutos)

| Minuto | Quién / qué | Mensaje |
|---|---|---|
| 0–1 | Diagrama de [Home](Home) | «Un backend, tres clientes; nadie toca la base de datos salvo la API» |
| 1–3 | **Escritorio** (ADMIN): importar de PotterDB, revisar un dato dudoso, editar la biografía | «PotterDB rellena, una persona decide lo dudoso, lo editado no se pisa» |
| 3–5 | **Android** (AUROR): autorretrato + lugar por GPS + vídeo corto | «El móvil aporta lo que solo un móvil puede dar» |
| 5–6 | **Escritorio**: `F5` y PDF con la galería | «El dato del móvil ya está aquí y en el informe» |
| 6–8 | **Unity**: retrato con `E`, Revelio + Accio | «La misma API alimenta una experiencia inmersiva» |
| 8–9 | **Android** en modo avión | «Caché `.anu` verificada con SHA-256» |
| 9–10 | GitHub **Actions** y Swagger | «CI con cobertura mínima del 80 %; contrato OpenAPI vivo» |

---

## 8. Plantilla de evidencias

| Prueba | Fecha | Resultado | Captura / log |
|---|---|---|---|
| 1.1 Salud | | ✅ / ❌ | |
| 2.1 Autorretrato Android → escritorio | | | |
| 2.4 Escritorio → Unity | | | |
| 4 Modo avión | | | |
| 6 CI verde | | | |

---

## Siguiente paso

- Si algo falla: [11 · Problemas frecuentes](11-Problemas-frecuentes)

[Volver al índice](Home)
