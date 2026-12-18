# 1 · Descripción del proyecto

## 1.1 Qué es

El **Anuario Digital de Hogwarts** es un sistema completo para construir, mantener y consultar un anuario de personajes del universo de Harry Potter. Lo forman un **backend propio** (API REST) y **tres clientes** que trabajan sobre los mismos datos:

| Cliente | Para quién | Qué aporta |
|---|---|---|
| Escritorio JavaFX | Personal del anuario (auror, administración) | Consultar, editar, importar, revisar, informes PDF y CSV |
| App Android | Personas que capturan datos en movilidad | Autorretrato, vídeo de presentación, lugar muggle por GPS, consulta sin conexión |
| Sala 3D en Unity | Visitantes | Recorrer una sala de exposiciones y consultar los retratos de forma inmersiva |

Es el **Reto 3** del equipo **CodeForge** (Alain, Aitor y Koldo).

---

## 1.2 Qué problema resuelve

La información de partida existe, pero no sirve tal cual para un anuario:

| Problema | Cómo lo resuelve el sistema |
|---|---|
| Los datos están en una API pública de terceros ([PotterDB](https://potterdb.com/)), con límites de peticiones y más de 5.000 páginas | Se importan **bajo demanda** y se guardan en una base propia: la consulta no depende de un tercero |
| Vienen **sucios**: HTML, textos en inglés, fechas como «circa 1926» o rangos, casas y roles fuera de lista, medidas sin unidad | Un **normalizador** los limpia y lo dudoso va a una **cola de revisión humana** en lugar de bloquear o inventar |
| Al reimportar se perdería lo corregido a mano | Cada ficha recuerda **qué campos se editaron** y la reimportación no los pisa |
| El anuario necesita datos que el origen no tiene: fotos propias, vídeos, ubicación, biografía | Medios validados por contenido real, ubicación con **GPS** desde el móvil y **ficha editorial XML** |
| Cada tipo de usuario necesita un cliente distinto, pero **los datos deben ser los mismos** | Una **única API** como puerta de entrada: lo capturado en un cliente se ve al instante en los otros |
| Hay que poder consultar sin red | Caché **`.anu`** (MessagePack con huella SHA-256) en escritorio y Android |
| No todos pueden hacer lo mismo | **Roles** (visitante, auror, administración) dentro de un token JWT |

---

## 1.3 Objetivo del proyecto

Construir un sistema **multiplataforma, coherente y verificable** que:

1. Centralice los datos del anuario en un backend que sea el **único dueño** de la lógica y del acceso a datos.
2. Guarde cada dato en el formato que mejor le encaja, como pide el pliego: **JSON** de origen, **PostgreSQL objeto-relacional**, **XML** en una base nativa (BaseX), **CSV** de intercambio y un **binario** para la consulta sin conexión.
3. Ofrezca tres experiencias distintas sobre los mismos datos: **gestión** (escritorio), **captura** (móvil) y **exposición** (3D).
4. Sea **reproducible** en otro equipo con un solo `docker compose up` y **comprobable** con pruebas automáticas y CI (cobertura mínima del 80 % en backend y escritorio).
5. Sea **seguro y accesible**: credenciales fuera del repositorio, contraseñas con Argon2id, logs sin secretos, interfaz traducida (es · eu · en) y navegable por teclado.

---

## 1.4 Alcance

| Incluido | Fuera de alcance |
|---|---|
| Importación de PotterDB por slug o búsqueda acotada, y volcado por línea de comandos | Sincronización automática y continua con PotterDB |
| CRUD de fichas con baja lógica y revisión de datos dudosos | Gestión de usuarios desde la API (las cuentas se siembran al arrancar) |
| Imágenes, vídeos ≤ 60 s, ubicación, ficha editorial | Edición de vídeo, subtítulos |
| Consulta sin conexión en escritorio y Android | Escritura sin conexión (no se encolan operaciones) |
| Sala 3D de solo lectura con minijuego | Edición de fichas desde Unity |

---

## 1.5 Contexto en imágenes

| Casos de uso del contrato | Cliente de escritorio |
|---|---|
| ![Casos de uso del anuario](img/03-casos-uso.png) | ![Ventana principal del escritorio](img/escritorio-anuario.png) |

---

## Siguiente

- [2 · Arquitectura del sistema](2-Arquitectura-del-sistema)

[Volver al inicio](Home)
