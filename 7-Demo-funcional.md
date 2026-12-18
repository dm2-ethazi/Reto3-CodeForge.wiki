# 7 · Demo funcional

Explicación del funcionamiento del sistema completo, contada como un recorrido real: un dato nace en PotterDB, se corrige en el escritorio, se completa desde el móvil y se expone en la sala 3D. Cada paso indica el caso de uso que demuestra.

Guías de uso detalladas de cada apartado:

| Apartado | Guía |
|---|---|
| API | [7.1 · Uso de la API](7.1-Uso-API) |
| Escritorio | [7.2 · Uso del escritorio](7.2-Uso-escritorio) |
| Android | [7.3 · Uso de Android](7.3-Uso-android) |
| Unity | [7.4 · Uso de la sala 3D](7.4-Uso-unity) |

---

## 7.1 Explicación del funcionamiento

### Escena 1 — La administración trae un personaje (escritorio · ADMIN)

La administradora entra en el cliente de escritorio. La API comprueba la contraseña (Argon2id) y le devuelve un token JWT con el rol `ADMIN`; la interfaz activa las acciones de administración.

![Pantalla de acceso](img/escritorio-login.png)

Pulsa **Importar** y busca «Dumbledore». La API consulta PotterDB, **normaliza** la ficha (traduce la casa, extrae el año de nacimiento, convierte la varita en un tipo compuesto) y la guarda en PostgreSQL. Si la imagen existe, la descarga como retrato. Lo que PotterDB da de forma dudosa —una fecha con «circa», por ejemplo— no bloquea nada: queda en **Revisar datos dudosos** para que una persona decida.

![Importación desde PotterDB](img/escritorio-importar.png)

### Escena 2 — Se corrige y se enriquece la ficha (escritorio)

En el anuario, la ficha aparece con sus filtros por casa y rol. La administradora pulsa **Editar ficha** y corrige el rol: solo viaja el campo cambiado (`PATCH`) y la API lo marca como **editado a mano**, así que una reimportación futura no lo pisará.

![Edición de la ficha](img/escritorio-editor-ficha.png)

Después escribe la **biografía, citas y curiosidades** en **Editorial XML**. El documento se valida contra el XSD y se guarda en BaseX. Si otra persona lo hubiera cambiado mientras tanto, el guardado se bloquea (`409`) en lugar de pisar su trabajo.

![Ficha editorial en el expediente](img/escritorio-anuario-editorial.png)

### Escena 3 — Un auror completa la ficha desde el móvil (Android · AUROR)

En la app Android, un auror abre la misma ficha. Saca un **autorretrato** con la cámara frontal, graba un **vídeo de presentación** (la grabación se corta sola a los 60 s) y guarda su **lugar muggle favorito** con el GPS. La API comprueba el tipo real de cada fichero, mide el vídeo con `ffprobe` y guarda los binarios por su huella SHA-256.

### Escena 4 — Todo aparece en el escritorio y en el informe

De vuelta en el escritorio, `F5`: la fila ya muestra el autorretrato y el lugar muggle. Nadie ha sincronizado nada: los dos clientes leen de la **misma API**.

![Ficha con el autorretrato subido](img/escritorio-anuario-autorretrato.png)

**Informes PDF** compone en el propio cliente, con JasperReports, un informe con los totales por casa y rol y la **galería de retratos**, donde el autorretrato sustituye al retrato importado.

### Escena 5 — Sin conexión

El móvil pierde la red (modo avión). La app sigue mostrando el anuario desde la caché **`.anu`** verificada con SHA-256, avisa de la fecha de los datos y desactiva la edición. Al volver la red, se recupera sola. En el escritorio, **Caché .anu** hace lo mismo y lo comprueba a la vista.

![Caché .anu verificada en el escritorio](img/escritorio-cache.png)

### Escena 6 — Un visitante recorre la sala 3D (Unity)

Un visitante abre la sala de exposiciones. Camina en primera persona, mira un retrato y pulsa **E**: la sala pide la ficha a la API y muestra el nombre, la casa, el rol y la **biografía que escribió la administración en la escena 2**, con el retrato en sepia. Después juega al minijuego: **Revelio** (`R`) descubre un cuadro robado, **Accio** (`F`) lo atrae y el cuadro vuelve a su marco.

| Estados de la sala | Maqueta del contrato |
|---|---|
| ![Estados de Unity](img/10-estados-unity.png) | ![Wireframe de Unity](img/14-wireframe-unity.png) |

---

## 7.2 Casos principales de uso

![Casos de uso del anuario](img/03-casos-uso.png)

| # | Caso de uso | Actor | Cliente | Escena |
|---|---|---|---|---|
| CU-01 | Consultar el anuario (personajes y casas) | Visitante | Los tres | 2, 6 |
| CU-02 | Buscar y filtrar por casa, rol y texto | Visitante | Escritorio, Android | 2 |
| CU-03 | Ver la ficha de un personaje (varita, alias, ubicación) | Visitante | Los tres | 2, 6 |
| CU-04 | Recorrer la exposición 3D e interactuar con retratos | Visitante | Unity | 6 |
| CU-05 | Subir autorretrato y vídeo de presentación | Auror | Android, escritorio | 3 |
| CU-06 | Registrar el lugar muggle favorito (GPS) | Auror | Android | 3 |
| CU-07 | Exportar CSV e informe PDF, consultar el XML | Auror | Escritorio | 4 |
| CU-08 | Administrar personajes (CRUD completo) | Administración | Escritorio | 2 |
| CU-09 | Importar datos de PotterDB y revisar los dudosos | Administración | Escritorio | 1 |
| CU-10 | Editar la ficha editorial y validar el XML (XSD) | Administración | Escritorio | 2 |
| CU-11 | Consultar los logs | Administración | API | — |
| CU-12 | Consultar sin conexión | Visitante | Escritorio, Android | 5 |

Diagramas de casos de uso por cliente: [7.2](7.2-Uso-escritorio#12-casos-de-uso), [7.3](7.3-Uso-android#12-casos-de-uso) y [7.4](7.4-Uso-unity#10-casos-de-uso).

---

## 7.3 Guion de la demo (10 minutos)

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

## 7.4 Plantilla de evidencias

| Prueba | Fecha | Resultado | Captura / log |
|---|---|---|---|
| 1.1 Salud | | ✅ / ❌ | |
| 2.1 Autorretrato Android → escritorio | | | |
| 2.4 Escritorio → Unity | | | |
| 4 Modo avión | | | |
| 6 CI verde | | | |

---

## Siguiente

- [8 · Problemas y mejoras](8-Problemas-y-mejoras)

[Volver al inicio](Home)
