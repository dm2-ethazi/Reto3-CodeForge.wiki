# 8 · Problemas y mejoras

Para resolver fallos al instalar o usar el sistema, ver [8.1 · Problemas frecuentes](8.1-Problemas-frecuentes). Esta página recoge las **dificultades reales del desarrollo** y lo que **mejoraríamos**.

---

## 8.1 Dificultades encontradas

| # | Dificultad | Qué pasaba | Cómo se resolvió |
|---|---|---|---|
| 1 | **Docker no arrancaba en Windows** | `docker compose up` fallaba con «Docker Desktop is unable to start»: WSL2 no podía iniciar porque faltaba la característica **Virtual Machine Platform** | Se habilitó con `dism /online /enable-feature /featurename:VirtualMachinePlatform /all` y reinicio; desde entonces el backend arranca con un solo comando |
| 2 | **El mismo personaje guardado en dos bases** | La primera versión del contrato duplicaba la ficha completa en PostgreSQL y en BaseX. El cliente lo cuestionó: obligaba a decidir qué copia manda en cada edición | Rediseño: **cada dato tiene un solo dueño**. Hechos en PostgreSQL, narrativa en BaseX, y solo cuatro datos de identidad replicados como índice ([5.3](5-Persistencia-de-datos#53-justificación-del-diseño)) |
| 3 | **Datos sucios de PotterDB** | Especie en inglés, fechas como «31 July 1926» o rangos «Between 1 September 1883 and 31 August 1884», años con «circa», medidas sin unidad, casas fuera de lista | Normalizador por campo y **cola de revisión humana** con seis motivos cerrados. Aceptar un año escrito como fecha completa daba `422`; se corrigió extrayendo los años de cuatro cifras y pidiendo elegir si hay varios |
| 4 | **Reimportar pisaba lo corregido** | Volver a traer una ficha sobrescribía lo editado desde las apps | `campos_editados` por ficha y UPSERT que respeta esos campos; `forzarOrigen` para aceptar PotterDB a propósito |
| 5 | **Volúmenes antiguos sin columnas nuevas** | `initdb` solo ejecuta el SQL con el volumen vacío: el servidor desplegado no recibía las columnas nuevas | Migraciones numeradas en `sql/migraciones` que la API aplica al arrancar; rellenan las columnas nuevas desde el JSON de origen |
| 6 | **Filtro «Sin casa»** | `casa=SinCasa` devolvía `422` y las fichas sin casa no se podían filtrar | Se acepta `SinCasa` como valor del filtro en la API y en Android |
| 7 | **JAR vacío desde el IDE** | Lanzar `jar:jar` desde el panel de Maven de IntelliJ o NetBeans generaba un JAR de pocos KB sin compilar nada | Extensión de Maven propia (`anuario-ciclo-jar`) que convierte `jar:jar` en el ciclo `package` completo |
| 8 | **El CI dejó de ejecutarse en las ramas de trabajo** | Al reescribir el workflow se perdió el filtro `feature/**` y los fallos se veían tarde, al integrar | Ramas `feature/*` listadas de forma explícita en `ci.yml` |
| 9 | **Despliegue tras reescribir una rama** | La rama remota se reescribió y el `git pull` del servidor no aplicaba | Copia de seguridad del commit anterior en una referencia, `reset` a la rama remota y reconstrucción de la imagen sin tocar los volúmenes |
| 10 | **Rendimiento de la sala 3D** | Con GPU integrada, la escena (luces, sombras, vídeos en los cuadros) iba lenta | `OptimizadorEscena`: 60 FPS, sombras dinámicas, prioridad de luces cercanas y resolución interna de URP reducida |
| 11 | **Coherencia entre tres clientes** | Cada cliente avanzaba a su ritmo y el contrato de la API cambió (perfil, nacimiento, revisión) | Contrato OpenAPI vivo en `/docs`, pruebas de contrato en Android y servidor de prueba en el escritorio |

---

## 8.2 Qué mejoraríamos con más tiempo

### Funcionalidad

| Mejora | Por qué |
|---|---|
| **Gestión de usuarios** desde la API y el escritorio (alta, baja, cambio de contraseña) | Hoy las cuentas solo se siembran al arrancar y no se pueden cambiar sin rehacer la base |
| **Ingesta programada** (TTL) desde PotterDB | Estaba prevista en el diseño; hoy la actualización es manual (por ficha, por búsqueda o con `app.volcado`) |
| **Reproducir el vídeo en el escritorio** | Hoy se sube y se describe, pero solo se reproduce en Android |
| **Escrituras sin conexión en Android** con cola y reintento | Hoy sin red solo se consulta |
| **Caché `.anu` en Unity** y URL configurable sin recompilar | La sala no funciona sin red y cambiar de servidor exige tocar la escena |
| **Búsqueda textual completa** (PostgreSQL `tsvector` + `unaccent`) | Al quitar la descripción, la búsqueda pasó a `ILIKE` en nombre, alias y lugar; no ignora tildes ni busca en la biografía |
| **Unificar el límite de vídeo** | El escritorio admite 60 MiB y la API y Android 80 MB |
| **Galería del PDF con imágenes WebP** | Java no lee WebP y esas fichas salen como «Sin foto» |

### Calidad y operación

| Mejora | Por qué |
|---|---|
| **Android en el CI** (pruebas, Detekt, Lint) y que `feature/android` dispare el workflow | Hoy Android se valida solo en local |
| **Pruebas automáticas en Unity** (EditMode/PlayMode) | La sala se valida a mano |
| **Copias de seguridad programadas** (`pg_dump` y exportación de BaseX) | El `.anu` es caché, no copia; hoy la seguridad depende de los volúmenes |
| **Métricas con Prometheus/Grafana** y alertas | Hoy las métricas salen de los logs y de endpoints propios |
| **Tokens de refresco** | La sesión caduca a los 30 min y obliga a volver a entrar |
| **Solo HTTPS** en Android | Hoy se permite HTTP para la demo en red local |
| **Auditoría de accesibilidad** con TalkBack y lector de pantalla en un dispositivo real | Las comprobaciones actuales son automáticas y manuales con teclado |
| **Mantener los README al día con el código** | Al escribir esta wiki se vio que el README seguía describiendo la búsqueda con `tsvector` tras la migración 004 |

---

## Siguiente

- [9 · Conclusión](9-Conclusion)

[Volver al inicio](Home)
