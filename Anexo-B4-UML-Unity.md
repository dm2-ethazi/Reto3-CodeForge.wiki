# Anexo B.4 · UML de la sala 3D (Unity)

Diagramas de la aplicación Unity (`unity/Assets/Scripts`, C#). Todas las clases heredan de `MonoBehaviour`; las referencias entre ellas se asignan en el Inspector (`[SerializeField]`) o con `GetComponent`. Uso de la aplicación: [7.4 · Uso de la sala 3D](7.4-Uso-unity).

---

## B.4.1 Diagrama de paquetes

```mermaid
flowchart LR
    subgraph Scripts["Assets/Scripts"]
        Player["Player<br/>PlayerMovement · MovimientoBrazo · EfectoVarita"]
        Cuadros["Cuadros<br/>InteraccionCuadros · CuadroInteractuable · GestorIndicador"]
        Api["Api<br/>ApiAnuario"]
        Mini["minijuego<br/>HUDHechizos · HechizoAccio · HechizoRevelio · HechizoLumos<br/>OndaRevelio · PinturaRobada · FlotarPintura · MensajeRecuperacion<br/>InteraccionNPCs · NPCInteractuable · GestorMusica"]
        Menu["Menu<br/>MenuJuego"]
        Rend["Rendimiento<br/>OptimizadorEscena"]
    end
    API[("API del anuario<br/>/api/v1")]
    Cuadros --> Api
    Cuadros --> Player
    Cuadros --> Mini
    Mini --> Player
    Mini --> Cuadros
    Menu --> Player
    Api -- "HTTP GET (UnityWebRequest)" --> API
```

---

## B.4.2 Diagrama de clases: jugador, cuadros y API

```mermaid
classDiagram
    direction LR
    class MonoBehaviour {
        <<Unity>>
    }
    class PlayerMovement {
        +float speed = 15
        +float sprintMultiplier = 1.5
        +float jumpHeight = 1.5
        +float gravity = -20
        +Transform playerCamera
        +float mouseSensitivity
        +Vector3 spawnPosition
        -CharacterController controller
        -float verticalVelocity
        -float cameraRotationX
        -Update()
    }
    class MovimientoBrazo {
        +CharacterController jugador
        +float velocidadBalanceo
        +float velocidadRespiracion
        -MoverBrazo(float)
        -BrazoEnReposo()
    }
    class EfectoVarita {
        -ParticleSystem particulasPermanentes
        -ParticleSystem destelloHechizo
        -Light luzLumos
        -Color colorLumos
        -Color colorRevelio
        -Color colorAccio
        +bool LumosActivo
        +LanzarRevelio()
        +LanzarAccio()
        +AlternarLumos()
        +ActivarLumos()
        +DesactivarLumos()
    }
    class InteraccionCuadros {
        +Camera camaraJugador
        +PlayerMovement movimientoJugador
        +ApiAnuario api
        +GestorIndicador gestorIndicador
        +GameObject panelFicha
        +TMP_Text textoNombre
        +Image imagenPersonaje
        +float distanciaInteraccion
        -CuadroInteractuable cuadroActual
        -DetectarCuadro()
        -Interactuar()
        -ResultadosBusqueda(JObject)
        -MostrarPersonaje(JObject)
        -ObtenerBiografia(JObject) string
        -AplicarFiltroSepia(Texture2D)
        -AbrirFicha()
        +CerrarFicha()
    }
    class CuadroInteractuable {
        +string personajeId
        +bool estaRobado
        +Renderer[] partesDelCuadro
        +Renderer[] renderersAura
        -GameObject retrato
        +ActualizarEstadoCuadro()
        +Resaltar()
        +QuitarResaltado()
    }
    class GestorIndicador {
        -GameObject indicador
        -GameObject teclaE
        -TMP_Text texto
        -string tipoActual
        +MostrarCuadro()
        +MostrarNPC()
        +Ocultar(string tipo)
        +OcultarTodo()
    }
    class ApiAnuario {
        -string urlBase
        -int tiempoEspera = 15
        +BuscarPersonaje(nombre, alCompletar, alError) IEnumerator
        +ObtenerPersonaje(id, alCompletar, alError) IEnumerator
        +ObtenerImagen(ruta, alCompletar, alError) IEnumerator
    }

    MonoBehaviour <|-- PlayerMovement
    MonoBehaviour <|-- InteraccionCuadros
    MonoBehaviour <|-- ApiAnuario
    MonoBehaviour <|-- CuadroInteractuable
    InteraccionCuadros --> ApiAnuario : pide la ficha
    InteraccionCuadros --> CuadroInteractuable : raycast
    InteraccionCuadros --> GestorIndicador
    InteraccionCuadros --> PlayerMovement : bloquea al leer
    MovimientoBrazo --> PlayerMovement : sigue al jugador
    MovimientoBrazo ..> EfectoVarita
```

---

## B.4.3 Diagrama de clases: minijuego, NPCs, menú y rendimiento

```mermaid
classDiagram
    direction LR
    class HUDHechizos {
        -Image imagenAccio
        -Image imagenRevelio
        -Image imagenLumos
        -HechizoAccio hechizoAccio
        -HechizoRevelio hechizoRevelio
        -EfectoVarita efectoVarita
        +EstablecerMirandoCuadro(bool)
        +EstablecerDialogoAbierto(bool)
    }
    class HechizoAccio {
        -Camera camaraJugador
        -float distanciaMaxima = 50
        -float velocidadAtraccion = 15
        -float cooldown = 3
        -Transform puntoAbsorcion
        -PinturaRobada pinturaMirada
        +float TiempoRestanteCooldown
        -DetectarPintura()
        -LanzarAccio()
    }
    class HechizoRevelio {
        -float distanciaDeteccion = 300
        -float duracionAura = 3
        -float cooldown = 5
        -OndaRevelio ondaRevelio
        +float TiempoRestanteCooldown
        -LanzarRevelio()
    }
    class HechizoLumos {
        -EfectoVarita efectoVarita
        -AlternarLumos()
    }
    class OndaRevelio {
        -GameObject esfera
        -float duracion = 1.5
        -float escalaFinal = 30
        +LanzarOnda()
    }
    class PinturaRobada {
        -GameObject aura
        -GameObject auraAccio
        -CuadroInteractuable cuadroOriginal
        -bool siendoAtraida
        -bool accioActivo
        -float tiempoRestanteRevelio
        +Revelar(float duracion)
        +MostrarAuraAccio(bool)
        +EstaSiendoAtraida() bool
        +AtraerHacia(destino)
        -MoverHaciaAbsorcion() IEnumerator
    }
    class FlotarPintura {
        -float amplitud
        -float velocidad
        +DetenerFlotacion()
    }
    class MensajeRecuperacion {
        +MensajeRecuperacion Instance$
        -TMP_Text textoMensaje
        -float duracion = 3
        +MostrarMensaje(string)
    }
    class InteraccionNPCs {
        -float distanciaInteraccion = 4
        -GestorIndicador gestorIndicador
        -HUDHechizos hudHechizos
        -NPCInteractuable npcActual
        -string[] dialogosActuales
        -int indiceDialogo
        -AbrirDialogo()
        -SiguienteDialogo()
        -CerrarDialogo()
        -EscribirTexto(string) IEnumerator
    }
    class NPCInteractuable {
        +string nombreNPC
        +CuadroInteractuable cuadroAsociado
        +string[] dialogosCuadroRobado
        +string[] dialogosCuadroRecuperado
        +string[] dialogos
        +ObtenerDialogos() string[]
    }
    class GestorMusica {
        +GestorMusica Instancia$
        -AudioClip musicaFondo
    }
    class MenuJuego {
        +bool Pausado$
        -Pantalla pantallaActual
        -Pantalla origenConfirmacion
        -Mostrar(Pantalla)
        -Empezar()
        -Continuar()
        -PedirConfirmacion()
        -ReiniciarPartida()
        -SalirAlInicio()
        -SalirDelJuego()
        -PausarVideos()
    }
    class Pantalla {
        <<enumeration>>
        Partida
        Inicio
        Pausa
        Confirmacion
    }
    class OptimizadorEscena {
        -Light[] luces
        -VideoPlayer[] videos
        -UniversalRenderPipelineAsset asset
        -RepartirSombras(Vector3)
        -GestionarVideos(Vector3)
        -EsGpuIntegrada()$ bool
    }

    HUDHechizos --> HechizoAccio
    HUDHechizos --> HechizoRevelio
    HUDHechizos --> EfectoVarita
    HechizoAccio --> PinturaRobada : AtraerHacia()
    HechizoAccio --> EfectoVarita
    HechizoRevelio --> PinturaRobada : Revelar()
    HechizoRevelio --> OndaRevelio : LanzarOnda()
    HechizoLumos --> EfectoVarita
    PinturaRobada --> FlotarPintura
    PinturaRobada --> CuadroInteractuable : estaRobado = false
    PinturaRobada --> MensajeRecuperacion
    InteraccionNPCs --> NPCInteractuable
    InteraccionNPCs --> GestorIndicador
    InteraccionNPCs --> HUDHechizos
    NPCInteractuable --> CuadroInteractuable : diálogo según estado
    MenuJuego *-- Pantalla
```

---

## B.4.4 Diagrama de estados: menú del juego (`MenuJuego`)

```mermaid
stateDiagram-v2
    [*] --> Inicio
    Inicio --> Partida : Empezar
    Inicio --> Confirmacion : Salir
    Partida --> Pausa : Esc
    Pausa --> Partida : Continuar / Esc
    Pausa --> Partida : Reiniciar partida
    Pausa --> Inicio : Salir al inicio
    Pausa --> Confirmacion : Salir al escritorio
    Confirmacion --> Pausa : Cancelar / Esc (si venía de Pausa)
    Confirmacion --> Inicio : Cancelar / Esc (si venía de Inicio)
    Confirmacion --> [*] : Sí
    note right of Pausa : Pausado = true\nsimulación y vídeos detenidos
```

---

## B.4.5 Diagrama de estados: cuadro robado (`PinturaRobada`)

```mermaid
stateDiagram-v2
    [*] --> Escondida
    Escondida --> Revelada : Revelio (R) · Revelar(3 s)
    Revelada --> Escondida : pasa el tiempo del aura
    Revelada --> Apuntada : el jugador la mira con Accio
    Escondida --> Apuntada : el jugador la mira con Accio
    Apuntada --> Revelada : deja de mirarla
    Apuntada --> Atraida : Accio (F) · AtraerHacia()
    Atraida --> Recuperada : llega al punto de absorción
    Recuperada --> [*]
    note right of Atraida : se detiene la flotación\ncolliders desactivados
    note right of Recuperada : cuadroOriginal.estaRobado = false\nmensaje de recuperación\nla pintura se desactiva
```

---

## B.4.6 Diagrama de secuencia: consultar un retrato

```mermaid
sequenceDiagram
    actor J as Jugador
    participant IC as InteraccionCuadros
    participant C as CuadroInteractuable
    participant GI as GestorIndicador
    participant A as ApiAnuario
    participant B as API del anuario
    J->>IC: mira un cuadro
    IC->>C: Raycast · Resaltar()
    IC->>GI: MostrarCuadro()
    J->>IC: pulsa E
    IC->>A: BuscarPersonaje(nombre)
    A->>B: GET /characters?q=nombre
    B-->>A: página de resultados
    A-->>IC: ResultadosBusqueda(JObject)
    IC->>A: ObtenerPersonaje(id)
    A->>B: GET /characters/{id}
    B-->>A: ficha JSON
    A-->>IC: MostrarPersonaje(JObject)
    IC->>A: ObtenerImagen(retrato)
    A->>B: GET /media/{sha256}
    B-->>A: imagen
    A-->>IC: Texture2D
    IC->>IC: AplicarFiltroSepia()
    IC-->>J: panel de la ficha (HUD oculto)
```

---

[Volver al Anexo B](Anexo-B-Diagramas-UML) · [Volver al inicio](Home)
