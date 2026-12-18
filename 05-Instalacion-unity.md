# 05 · Instalación de la sala 3D (Unity)

La sala de exposiciones es una experiencia **en primera persona**: ocho retratos interactivos abren la ficha del personaje con los datos de la API, hay NPCs con diálogos y un minijuego de hechizos para recuperar cuadros robados.

---

## Antes de empezar

- Unity Hub y el editor **6000.3.24f1** ([01 · Requisitos](01-Requisitos#6-unity-hub-y-editor-6000324f1)).
- Conexión con la API: la sala lee de `https://anuario-api.tailcfa8c2.ts.net/api/v1` (ver [12 · Personalizar](12-Personalizar-servidor-y-cuentas#4-unity-url-en-apianuariocs) para cambiarla).

---

## Paso 1 — Abrir el proyecto

1. Unity Hub → **Add → Add project from disk** → carpeta `unity/` del repositorio.
2. Ábrelo con **6000.3.24f1**. La primera importación crea `Library/` y tarda varios minutos.

✅ El editor abre sin errores rojos en la **Console**.

> Si Unity Hub propone otra versión, cancela: abrirlo con otra versión reimporta todo y puede cambiar los assets.

---

## Paso 2 — Abrir la escena

**Project → Assets/Scenes → `ZonaPrincipal.unity`** (doble clic).

✅ En la **Hierarchy** aparecen el jugador, los cuadros, los NPCs, el HUD y los menús.

---

## Paso 3 — Jugar dentro del editor

1. Pulsa **Play**.
2. En el menú de inicio, pulsa **Empezar**.
3. Haz clic en la vista **Game** para capturar el ratón.
4. Muévete con `WASD`, acércate a un retrato y pulsa `E`.

✅ Se abre la ficha del personaje con sus datos y su imagen en sepia, sacados de la API.

Controles completos y minijuego: [09 · Uso de la sala 3D](09-Uso-unity).

---

## Paso 4 — Generar el ejecutable de Windows

1. **File → Build Profiles**.
2. Elige **Windows** y comprueba que `ZonaPrincipal` está en **Scene List**.
3. Pulsa **Build** y elige una carpeta **fuera** de `Assets/` (por ejemplo `unity/Builds/Windows`).

✅ Se genera un `.exe` con su carpeta `_Data`. Al abrirlo aparece el menú de inicio.

> `unity/.gitignore` excluye `Library/`, `Temp/` y `Logs/`. Las builds **no se suben** al repositorio: comprueba con `git status` que la carpeta de build no aparece antes de hacer commit.

---

## Estructura del proyecto

```text
unity/Assets/
  Scenes/        ZonaPrincipal.unity
  Scripts/
    Api/           ApiAnuario                       (UnityWebRequest → API)
    Cuadros/       InteraccionCuadros, CuadroInteractuable, GestorIndicador
    Player/        PlayerMovement, MovimientoBrazo, EfectoVarita
    minijuego/     HUDHechizos, HechizoAccio, HechizoRevelio, HechizoLumos,
                   OndaRevelio, PinturaRobada, FlotarPintura, MensajeRecuperacion,
                   InteraccionNPCs, NPCInteractuable, GestorMusica
    Menu/          MenuJuego
    Rendimiento/   OptimizadorEscena
  Prefabs/       Albus, McGonagall, Nimphadora, Lion, Cuadro, Puerta, Columna, antorchas…
  Models/        decor, estructura, luz, npc, player
  Materials/  Animations/  Audios/  Fonts/  Textures/
```

Diagrama de clases: [15 · Modelo UML](15-Modelo-UML#7-clases-de-unity-c).

---

## Problemas típicos

| Síntoma | Causa | Solución |
|---|---|---|
| Errores de compilación al abrir | Versión de Unity distinta | Abre con 6000.3.24f1 exactamente |
| Textos rosas o sin fuente | TextMeshPro sin importar | **Window → TextMeshPro → Import TMP Essential Resources** |
| La ficha sale vacía | API inaccesible | Abre `<URL>/health` en el navegador; mira la Console |
| El ratón no gira la cámara | Cursor sin capturar | Haz clic izquierdo en la vista Game |

Más en [11 · Problemas frecuentes](11-Problemas-frecuentes#5-unity).

---

## Siguiente paso

- Jugar: [09 · Uso de la sala 3D](09-Uso-unity)
- Probar todo junto: [10 · Verificación y demo](10-Verificacion-y-demo)

[Volver al índice](Home)
