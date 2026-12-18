# Unity 3D · Sala de exposiciones

**Carpeta:** `unity/` · **Stack:** Unity 6.3 LTS (6000.3.24f1), C#, URP, Input System,
UnityWebRequest, Newtonsoft.Json, TextMeshPro, Video Player

## Para qué sirve

Convierte la consulta del anuario en una **experiencia inmersiva**: una sala de exposiciones
de Hogwarts recorrible en primera persona. Los **retratos** de las paredes son interactivos y
abren la ficha del personaje con los datos de la API, sin duplicar información en la escena.
Incluye NPCs con diálogos y un **minijuego de hechizos** para recuperar cuadros robados.

## Cómo está hecho

Escena principal: `Assets/Scenes/ZonaPrincipal.unity`.

| Carpeta `Assets/Scripts` | Clases | Qué hacen |
| --- | --- | --- |
| `Player/` | `PlayerMovement`, `MovimientoBrazo`, `EfectoVarita` | Movimiento en primera persona, cámara con ratón, brazo y varita. |
| `Cuadros/` | `InteraccionCuadros`, `CuadroInteractuable`, `GestorIndicador` | Raycast desde la cámara, resaltado del cuadro, indicador «pulsa E», apertura de la ficha. |
| `Api/` | `ApiAnuario` | `GET /characters?q=…` y `GET /characters/{id}` con `UnityWebRequest`; descarga de la imagen (efecto sepia). |
| `minijuego/` | `HUDHechizos`, `HechizoAccio`, `HechizoRevelio`, `HechizoLumos`, `OndaRevelio`, `PinturaRobada`, `FlotarPintura`, `MensajeRecuperacion`, `InteraccionNPCs`, `NPCInteractuable`, `GestorMusica` | Hechizos con cooldown, cuadros robados, diálogos con NPCs, música. |
| `Menu/` | `MenuJuego` | Menú de inicio, pausa (ESC) y confirmación; congela el juego y los vídeos. |
| `Rendimiento/` | `OptimizadorEscena` | 60 FPS, sombras dinámicas, prioridad de luces cercanas, resolución URP en GPU integrada. |

Otras carpetas: `Animations/`, `Audios/` (música y voces de hechizos), `Fonts/` (Cinzel,
IM Fell English), `Materials/`, `Models/` (decoración, estructura, luces, NPCs, jugador),
`Prefabs/` (Albus, McGonagall, Nimphadora, Lion, cuadros, antorchas, columnas…), `Textures/`.

Los retratos animados son **vídeos** reproducidos en una **Render Texture** dentro del marco.

Diagrama de clases: [[Modelo UML]] (sección 7).

### Flujo de un retrato

```mermaid
sequenceDiagram
    actor J as Jugador
    participant IC as InteraccionCuadros
    participant C as CuadroInteractuable
    participant API as ApiAnuario
    participant B as Backend
    J->>IC: mira un cuadro
    IC->>C: raycast → resaltar + indicador
    J->>IC: pulsa E
    IC->>API: buscar personaje
    API->>B: GET /characters?q=nombre
    B-->>API: resumen
    API->>B: GET /characters/{id}
    B-->>API: ficha JSON
    API-->>IC: datos + imagen (sepia)
    IC-->>J: ficha en pantalla (juego y HUD en pausa)
```

---

## Guía de uso

### Abrir el proyecto

1. Instala **Unity Hub** y **Unity 6.3 LTS** (6000.3.x).
2. Clona el repositorio y abre la carpeta `unity/` desde Unity Hub.
3. Espera a que importe los recursos.
4. Abre `Assets/Scenes/ZonaPrincipal.unity`.
5. Pulsa **Play**.

Para una build: **File → Build Profiles → Windows → Build**.

La API debe ser accesible desde el equipo (por defecto la desplegada, configurada en
`ApiAnuario.cs`).

### Controles

| Tecla | Acción |
| --- | --- |
| `W` `A` `S` `D` | Moverse |
| Ratón | Mirar |
| Clic izquierdo | Capturar el cursor |
| `Shift` izquierdo | Correr |
| `Espacio` | Saltar |
| `E` | Interactuar con cuadros y NPCs |
| `N` | Avanzar en un diálogo |
| `F` | Hechizo **Accio** |
| `R` | Hechizo **Revelio** |
| `L` | Hechizo **Lumos** (encender/apagar) |
| `Esc` | Menú de pausa |

### 1. Explorar y consultar retratos

1. Recorre la sala y mira un retrato: se resalta y aparece el indicador.
2. Pulsa **E**: se abre la ficha (nombre, casa, rol, descripción e imagen) con los datos de la API.
3. Cierra la ficha para seguir explorando. Mientras está abierta, el HUD se oculta y los retratos se pausan.

### 2. Hablar con los NPCs

1. Acércate a un personaje hasta ver el indicador.
2. Pulsa **E** para empezar y **N** para avanzar las frases.
3. Al terminar el diálogo se cierra solo; mientras dura, no te mueves.

### 3. Minijuego: recuperar los cuadros robados

1. Lanza **Revelio** (`R`, cooldown 5 s): una onda revela con un aura los cuadros robados cercanos.
2. Apunta a un cuadro revelado y lanza **Accio** (`F`, cooldown 3 s): el cuadro vuela hacia ti.
3. El cuadro vuelve a su marco original y aparece el mensaje de recuperación.
4. Usa **Lumos** (`L`) para iluminar las zonas oscuras con la varita.

El HUD muestra cada hechizo: cambia de color durante el cooldown y Lumos brilla cuando está activo.

### 4. Menús

- **Inicio:** Empezar o Salir.
- **Pausa (`Esc`):** Continuar, Reiniciar, Volver al inicio, Salir al escritorio.
- Las salidas piden **confirmación**. Al abrir un menú se detienen el juego y las animaciones.
