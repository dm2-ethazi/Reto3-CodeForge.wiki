# 12 · Personalizar el servidor y las cuentas

Cómo apuntar cada cliente a **otro servidor** y cómo cambiar los **secretos** y las **cuentas** del backend.

---

## 1. Dónde vive cada cosa

| Qué | Dónde | Cómo se cambia |
|---|---|---|
| Secreto JWT, cuentas, puertos, BaseX | `backend/.env` (no versionado) | Editar y recrear el contenedor |
| URL de la API · escritorio | `-Danuario.api`, `ANUARIO_API` o **Ajustes del servidor** | Sin recompilar |
| URL de la API · Android | **Configuración** en la app (valor inicial en `SessionStorage.DEFAULT_URL`) | Sin recompilar |
| URL de la API · Unity | Campo `urlBase` del componente `ApiAnuario` en la escena | Inspector + nueva build |

Valor por defecto en los tres clientes: `https://anuario-api.tailcfa8c2.ts.net/api/v1`.

---

## 2. Cambiar el secreto JWT

1. Genera una cadena larga y aleatoria:

   ```powershell
   [Convert]::ToBase64String((1..48 | ForEach-Object { Get-Random -Maximum 256 }))
   ```

2. Ponla en `backend/.env`:

   ```dotenv
   ANUARIO_JWT_SECRETO=<la-cadena>
   ```

3. Recrea la API:

   ```powershell
   docker compose up -d --force-recreate api
   ```

✅ Los tokens anteriores dejan de valer (`401`): todos los clientes deben volver a iniciar sesión.

---

## 3. Cambiar las cuentas sembradas

Al arrancar, la API crea **una cuenta ADMIN y una AUROR** con los valores de `.env`, **solo si la tabla de usuarios está vacía**:

```dotenv
ANUARIO_ADMIN_CORREO=admin@anuario.local
ANUARIO_ADMIN_CLAVE=<clave-nueva>
ANUARIO_AUROR_CORREO=auror@anuario.local
ANUARIO_AUROR_CLAVE=<clave-nueva>
```

> ⚠️ Si la base ya tiene usuarios, cambiar el `.env` **no** cambia las cuentas existentes. Para resembrarlas en una demo, `docker compose down -v` (borra **todos** los datos) y vuelve a levantar.

Las contraseñas se guardan con **Argon2id**; nunca en claro.

---

## 4. Unity: URL en `ApiAnuario.cs`

`urlBase` es un `[SerializeField]`: el valor que vale es el **guardado en la escena**, no el del código.

1. Abre `ZonaPrincipal.unity`.
2. En la **Hierarchy**, selecciona el objeto que tiene el componente **Api Anuario**.
3. En el **Inspector**, cambia **Url Base** (por ejemplo `http://<IP_DEL_PC>:8000/api/v1`).
4. Guarda la escena (`Ctrl+S`) y genera la build de nuevo.

✅ Al pulsar `E` en un retrato, la ficha viene del servidor nuevo.

---

## 5. Escritorio

```powershell
java "-Danuario.api=http://<IP_DEL_PC>:8000/api/v1" -jar target\anuario-desktop-win.jar
```

o `$env:ANUARIO_API = "…"` antes de arrancar, o **Ajustes del servidor** en la pantalla de acceso (se guarda en las preferencias del usuario).

---

## 6. Android

**Configuración → Servidor de la API → Guardar servidor → Comprobar servidor.**

- Solo el origen (`http://192.168.1.20:8000`) → se completa con `/api/v1/`.
- No se admiten credenciales, `?parámetros` ni `#fragmentos`.
- Cambiar de servidor cierra la sesión y separa la caché.

Para cambiar el valor **inicial** de una instalación nueva: edita `DEFAULT_URL` en `app/src/main/java/com/codeforge/codeforge/data/session/SessionStorage.kt` y recompila.

> La app permite HTTP en claro (`network_security_config.xml`) para poder usar el backend en la red local. Fuera de una red controlada, usa HTTPS.

---

## 7. Publicar la API (como la demo)

La instancia de referencia corre con el mismo `docker-compose.yml` en un servidor propio y se publica por HTTPS con **Tailscale**. Para la tuya:

1. Clona el repo en el servidor y crea `backend/.env` con secretos **propios**.
2. `docker compose up -d --build`.
3. Publica el puerto 8000 tras HTTPS (Tailscale Funnel, un proxy inverso con certificado, etc.).
4. Comprueba `https://<tu-dominio>/health`.
5. Apunta los clientes como en los pasos 4–6.

---

## 8. Checklist después de cambiar credenciales

- [ ] `/health` responde.
- [ ] Login con las cuentas nuevas en `POST /auth/token`.
- [ ] Escritorio y Android vuelven a entrar.
- [ ] Ningún `.env` aparece en `git status`.

---

## 9. Qué NO debes cambiar

- Los nombres de las rutas `/api/v1/...` ni los campos JSON: los tres clientes dependen de ellos.
- El dominio de casas (`casa_hogwarts`) sin migración SQL.
- El `anuario.xsd` sin actualizar los documentos de BaseX (`POST /xml/reindexar`).
- Ficheros de `sql/` ya aplicados: los cambios van como **nueva** migración en `sql/migraciones`.

[Volver al índice](Home)
