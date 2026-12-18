# 11 · Problemas frecuentes

Busca el síntoma en la sección del apartado. Si no aparece, sigue [7. Cómo pedir ayuda](#7-cómo-pedir-ayuda-con-un-fallo).

---

## 1. Entorno y versiones

| Síntoma | Causa | Solución |
|---|---|---|
| `docker: command not found` / el motor no arranca | Docker Desktop cerrado o WSL2 desactualizado | Abre Docker Desktop y espera al verde; `wsl --update` |
| `java -version` muestra 17 o anterior | Hay otro JDK primero en el `PATH` | Instala JDK 21 y ponlo primero, o define `JAVA_HOME` |
| `adb` no se reconoce | `platform-tools` fuera del `PATH` | Añade `%LOCALAPPDATA%\Android\Sdk\platform-tools` |
| Unity Hub pide «actualizar» el proyecto | Editor distinto de 6000.3.24f1 | Instala exactamente esa versión |

---

## 2. Servidor

| Síntoma | Causa | Solución |
|---|---|---|
| `port is already allocated` | 8000, 5432 o 1984 ocupado | Cambia `ANUARIO_PUERTO`, `ANUARIO_PG_PUERTO` o `ANUARIO_BASEX_PUERTO` en `.env` |
| `/health` dice `"persistencia":"memoria"` | Falta `ANUARIO_DATABASE_URL` | Arranca con Docker Compose o define la variable |
| La API tarda y luego avisa de BaseX | BaseX aún arrancando | Espera: reintenta 40 s (`ANUARIO_BASEX_ESPERA_S`) |
| BaseX nunca responde | Volumen corrupto | `docker compose down -v` y vuelve a levantar (**borra los datos**) |
| Columna que no existe tras actualizar | Volumen antiguo sin migrar | Reinicia la API: aplica `sql/migraciones` al arrancar |
| `401` con la cuenta del `.env` | Las cuentas solo se siembran con la tabla vacía | Ver [12 · Cambiar las cuentas](12-Personalizar-servidor-y-cuentas#3-cambiar-las-cuentas-sembradas) |
| `415 MEDIO_NO_VALIDO` con un vídeo bueno | Pasa de 60 s o no es MP4 | Recórtalo; comprueba la duración real |
| `502 IMPORTACION_ERROR` | PotterDB caído o limitando | Espera y reintenta (la API ya reintenta ante 429/5xx) |
| Mac con ARM: BaseX no arranca | Imagen sin build ARM | Añade `platform: linux/amd64` al servicio `basex` |
| Necesito ver qué pasó | — | `docker compose logs -f api` o `GET /api/v1/logs` (ADMIN); busca el `X-Request-Id` |

---

## 3. Cliente de escritorio

| Síntoma | Causa | Solución |
|---|---|---|
| El JAR pesa pocos KB | Extensión `anuario-ciclo-jar` no cargada | Borra `~/.m2/repository/com/codeforge/anuario-ciclo-jar` y `.\mvnw.cmd -DskipTests package` |
| `ClassNotFoundException` al abrir | Abriste `original-anuario-desktop-win.jar` | Usa `anuario-desktop-win.jar` |
| Punto granate en el acceso | URL mala o API caída | **Ajustes del servidor**; la URL acaba en `/api/v1` |
| Botón gris | El rol no lo permite | Entra con otra cuenta |
| Editorial no guarda | Otro la cambió (`409 CONFLICTO_EDICION`) | Recarga y vuelve a aplicar tus cambios |
| Foto «Sin foto» en el PDF | WebP no lo lee Java | Sube JPG o PNG |
| En Linux no abre | Faltan GTK 3 / fontconfig | `sudo apt install libgtk-3-0 fontconfig` |

---

## 4. Android

| Síntoma | Causa | Solución |
|---|---|---|
| `SDK location not found` | Falta `local.properties` | Abre el proyecto en Android Studio |
| **Comprobar servidor** falla con la IP del PC | Cortafuegos o permiso de red local | Permite el puerto 8000 en red privada; concede el permiso |
| Usaste `127.0.0.1` | Es el propio móvil | IP del PC o `10.0.2.2` en el emulador |
| No aparecen los botones de edición | Visitante, sin red o servidor no sano | Inicia sesión como AUROR/ADMIN con red |
| La sesión se cierra sola | `401`: token caducado o servidor cambiado | Vuelve a entrar |
| La cámara no abre | Permiso denegado | Ajustes del sistema → Apps → CodeForge → Permisos |
| Aviso de datos antiguos | Usando la caché `.anu` | Recupera la red; reintenta cada 15 s |

Para diagnosticar: `adb exec-out run-as com.codeforge.codeforge cat files/logs/codeforge.log`.

---

## 5. Unity

| Síntoma | Causa | Solución |
|---|---|---|
| Fichas vacías al pulsar `E` | API inaccesible | Abre `<URL>/health` en el navegador; revisa la **Console** |
| Cambié la URL en el código y no cambia | El valor guardado en la escena manda | Cámbiala en el **Inspector** del componente `ApiAnuario` ([12](12-Personalizar-servidor-y-cuentas#4-unity-url-en-apianuariocs)) |
| El ratón no mueve la cámara | Cursor sin capturar | Clic izquierdo en la vista Game |
| Los hechizos no responden | Están en cooldown | Mira el color del icono en el HUD |
| Textos rosas | TMP Essentials sin importar | **Window → TextMeshPro → Import TMP Essential Resources** |
| Va lento en portátil | GPU integrada | `OptimizadorEscena` baja la resolución; cierra otras apps |

---

## 6. Git y CI

| Síntoma | Causa | Solución |
|---|---|---|
| El CI no se ejecuta en `feature/android` | El workflow no incluye esa rama | Abre un PR a `Develop` (sí se ejecuta) o añádela en `ci.yml` |
| CI rojo por cobertura | Bajó del 80 % | Añade pruebas a la lógica que tocaste |
| Subí un `.env` por error | — | Bórralo del índice (`git rm --cached`), **rota** el secreto y las claves |

---

## 7. Cómo pedir ayuda con un fallo

Abre un *issue* con:

1. Apartado y versión (rama y commit: `git log -1 --oneline`).
2. Pasos exactos para reproducirlo.
3. Qué esperabas y qué pasó.
4. El `X-Request-Id` / `traza_id` de la respuesta de error, si lo hay.
5. Las líneas relevantes del log (backend o `codeforge.log`), **sin** tokens ni contraseñas.

[Volver al índice](Home)
