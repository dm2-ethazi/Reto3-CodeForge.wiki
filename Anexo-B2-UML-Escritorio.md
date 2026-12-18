# Anexo B.2 · UML del cliente de escritorio (JavaFX)

Diagramas de la aplicación de escritorio (`desktop/src/main/java/com/codeforge/anuario`, Java 21 + JavaFX 21). No hay inyección de dependencias: `AnuarioApp` crea un único `ApiCliente`, y los controladores reciben sus servicios por constructor antes de cargar su FXML con `Dialogos.abrir(...)`. Instalación: [6.3](6.3-Instalacion-escritorio) · Uso: [7.2](7.2-Uso-escritorio).

---

## B.2.1 Diagrama de paquetes

```mermaid
flowchart TB
    raiz["com.codeforge.anuario<br/>Lanzador · AnuarioApp"]
    nav["navegacion<br/>Navegacion · Dialogos"]
    ctl["controlador<br/>Login · Anuario · Ficha · EditorFicha · Editorial · Medios<br/>Ubicacion · Importar · Revision · Informe · Cache · Ajustes · Ayuda"]
    srv["servicio<br/>ApiCliente · SesionServicio · FichaServicio · DetalleListadoServicio<br/>EditorialServicio · MediosServicio · CacheServicio · InformeServicio · ValidacionRevision"]
    mod["modelo<br/>records y enums: Personaje · Sesion · FiltroPersonajes · ErrorApi …"]
    cfg["config<br/>AjustesCliente · Preferencias"]
    ut["utiles<br/>I18n · Formato · Avisos · Iconos · Fuentes · Tipografia · Recortes"]
    fxml[/"resources: *.fxml · CSS · i18n · informe .jrxml"/]
    API[("API del anuario")]
    raiz --> nav
    raiz --> cfg
    nav --> ctl
    ctl --> srv
    ctl --> ut
    ctl --> fxml
    srv --> mod
    srv --> cfg
    srv -- "HTTP + JSON (java.net.http, Jackson)" --> API
```

---

## B.2.2 Diagrama de clases: arranque, navegación y servicios

```mermaid
classDiagram
    direction LR
    class Lanzador {
        +main(String[])$
    }
    class Application {
        <<JavaFX>>
    }
    class AnuarioApp {
        +init()
        +start(Stage)
    }
    class Navegacion {
        -ApiCliente api
        -SesionServicio sesion
        -MediosServicio medios
        -Stage escenario
        +conectar(Stage)
        +mostrarAcceso()
        +mostrarAnuario() AnuarioControlador
        +cambiarIdioma(Idioma)
        +salir()
    }
    class Dialogos {
        +abrir(fxml, controlador, titulo, ancho, alto, duenio)$
        +estilizar(Alert)$
    }
    class AjustesCliente {
        <<record>>
        +URI base
        +Duration tiempoConexion
        +Duration tiempoPeticion
        +porDefecto()$ AjustesCliente
        +conBase(String)$ AjustesCliente
    }
    class Preferencias {
        +servidor()$ Optional~String~
        +guardarServidor(String)$
        +idioma()$ Idioma
        +guardarIdioma(Idioma)$
    }
    class ApiCliente {
        -HttpClient http
        -ObjectMapper json
        -String token
        +usarToken(String)
        +olvidarToken()
        +iniciarSesion(correo, clave) TokenRespuesta
        +listar(FiltroPersonajes) PaginaPersonajes
        +personaje(UUID) Personaje
        +crearPersonaje(...)
        +parchearPersonaje(...)
        +eliminarPersonaje(UUID)
        +guardarUbicacion(...)
        +subirMedio(...)
        +importarPotterDb(...)
        +revisar(...)
        +documentoXml(slug)
        +guardarEditorial(...)
        +informe() InformeAnuario
        +exportarCsv(...) byte[]
        +estadoCache() EstadoCache
        +descargarCache() CacheDescargada
    }
    class SesionServicio {
        -Sesion actual
        +entrar(correo, clave) Sesion
        +sesion() Optional~Sesion~
        +vigente() boolean
        +salir()
    }
    class FichaServicio {
        +crear(DatosFicha)
        +actualizar(UUID, antes, despues)
        +eliminar(UUID)
        +guardarUbicacion(UUID, UbicacionMuggle)
        +subirAutorretrato(...)
        +subirVideo(...)
        +importar(ImportacionSolicitud) ImportacionResultado
        +revisar(UUID, campo, decision) RevisionAplicada
        +exportar(FiltroPersonajes) byte[]
    }
    class DetalleListadoServicio {
        +cacheado(UUID) Optional~Personaje~
        +cargar(List) Map
        +limpiar()
        +close()
    }
    class EditorialServicio {
        +documento(slug) DocumentoXml
        +guardar(Personaje, Editorial, etag) Personaje
    }
    class MediosServicio {
        +url(String, boolean) String
        +cacheada(String, boolean) Image
        +pedir(String, boolean, ok, error)
    }
    class CacheServicio {
        +estado() EstadoCache
        +descargar(Path) SobreAnuario
        +leer(Path) SobreAnuario
        +sha256(byte[])$ String
    }
    class InformeServicio {
        +pdf(InformeAnuario, origen) byte[]
        +guardar(InformeAnuario, origen, Path)
        +galeria(ApiCliente, FiltroPersonajes)$ Galeria
    }
    class ValidacionRevision {
        +validar(campo, texto)$ Resultado
    }

    Lanzador ..> AnuarioApp : launch
    Application <|-- AnuarioApp
    AnuarioApp --> ApiCliente : crea uno
    AnuarioApp --> Navegacion
    ApiCliente --> AjustesCliente
    AjustesCliente ..> Preferencias : servidor guardado
    Navegacion --> SesionServicio
    Navegacion --> MediosServicio
    SesionServicio --> ApiCliente
    FichaServicio --> ApiCliente
    DetalleListadoServicio --> ApiCliente
    EditorialServicio --> ApiCliente
    MediosServicio --> ApiCliente
    CacheServicio --> ApiCliente
    InformeServicio ..> ApiCliente
```

---

## B.2.3 Diagrama de clases: controladores

```mermaid
classDiagram
    direction LR
    class LoginControlador {
        +initialize()
        +entrar()
        +alternarClave()
        +abrirAjustes()
        +abrirAyuda()
    }
    class AnuarioControlador {
        -SesionServicio sesion
        -ApiCliente api
        -MediosServicio medios
        -FichaServicio escrituras
        -DetalleListadoServicio detalles
        +initialize()
        +aplicarFiltros()
        +nuevaFicha()
        +editarFicha()
        +borrarFicha()
        +generarInforme()
    }
    class FichaControlador {
        -MediosServicio medios
        +initialize()
        +ampliarRetrato()
    }
    class EditorFichaControlador {
        +guardarFicha()
        +cancelar()
    }
    class EditorialControlador {
        +guardarEditorial()
        +cerrarVentana()
    }
    class MediosControlador {
        +elegirAutorretrato()
        +elegirVideo()
    }
    class UbicacionControlador {
        +guardarUbicacion()
        +cancelar()
    }
    class ImportarControlador {
        +buscarEnPotterdb()
        +importarCandidato()
        +revisarPendientes()
    }
    class RevisionControlador {
        +mantenerElegidos()
        +normalizar()
        +noNormalizar()
    }
    class InformeControlador {
        +generarPdf()
        +exportarCsv()
    }
    class CacheControlador {
        +descargarSobre()
        +guardarComo()
        +comprobarCopia()
    }
    class AjustesControlador {
        +probarConexion()
        +guardar()
    }
    class AyudaControlador {
        +cerrar()
    }

    LoginControlador --> SesionServicio
    LoginControlador ..> AjustesControlador : abre
    LoginControlador ..> AyudaControlador : abre
    AnuarioControlador *-- FichaControlador : panel de detalle
    AnuarioControlador ..> EditorFichaControlador : Dialogos.abrir
    AnuarioControlador ..> EditorialControlador : Dialogos.abrir
    AnuarioControlador ..> MediosControlador : Dialogos.abrir
    AnuarioControlador ..> UbicacionControlador : Dialogos.abrir
    AnuarioControlador ..> ImportarControlador : Dialogos.abrir
    AnuarioControlador ..> InformeControlador : Dialogos.abrir
    AnuarioControlador ..> CacheControlador : Dialogos.abrir
    AnuarioControlador ..> AjustesControlador : Dialogos.abrir
    ImportarControlador ..> RevisionControlador : Dialogos.abrir
    AnuarioControlador --> DetalleListadoServicio
    EditorFichaControlador --> FichaServicio
    UbicacionControlador --> FichaServicio
    MediosControlador --> FichaServicio
    ImportarControlador --> FichaServicio
    RevisionControlador --> FichaServicio
    RevisionControlador ..> ValidacionRevision
    InformeControlador --> FichaServicio
    InformeControlador ..> InformeServicio
    EditorialControlador --> EditorialServicio
    CacheControlador --> CacheServicio
```

---

## B.2.4 Diagrama de clases: modelo (records y enums)

```mermaid
classDiagram
    direction LR
    class Personaje {
        <<record>>
        +UUID id
        +String slug
        +String nombre
        +Casa casa
        +String rol
        +List~String~ alias
        +Varita varita
        +UbicacionMuggle ubicacionMuggle
        +String especie
        +String patronus
        +LocalDate fechaNacimiento
        +Medios medios
        +Editorial editorial
        +Instant actualizadoEn
        +tieneEditorial() boolean
    }
    class PersonajeResumen {
        <<record>>
        +UUID id
        +String nombre
        +Casa casa
        +String rol
        +String retrato
    }
    class PaginaPersonajes {
        <<record>>
        +int total
        +int pagina
        +int paginas
        +List~PersonajeResumen~ elementos
        +hayAnterior() boolean
        +haySiguiente() boolean
    }
    class FiltroPersonajes {
        <<record>>
        +String q
        +Casa casa
        +String rol
        +Orden orden
        +int pagina
        +int tamano
    }
    class Varita {
        <<record>>
        +String madera
        +String nucleo
        +Double longitudCm
    }
    class UbicacionMuggle {
        <<record>>
        +double latitud
        +double longitud
        +String nombreLugar
    }
    class Medios {
        <<record>>
        +String retrato
        +String autorretrato
        +String video
    }
    class Editorial {
        <<record>>
        +List~String~ biografia
        +List~String~ citas
        +List~String~ curiosidades
        +List~String~ etiquetas
        +String revisionUsuario
        +Instant revisionFecha
    }
    class Sesion {
        <<record>>
        +String token
        +String correo
        +Rol rol
        +Instant expiraEn
        +caducada() boolean
        +puedeEscribir() boolean
        +esAdmin() boolean
    }
    class SobreAnuario {
        <<record>>
        +int version
        +Instant generadoEn
        +int total
        +List~PersonajeResumen~ personajes
        +String sha256
        +huellaCoincide(String) boolean
    }
    class ErrorApi {
        +int estado
        +String codigo
        +String trazaId
        +List~DetalleError~ detalles
        +pista() String
    }
    class RuntimeException
    class Casa {
        <<enumeration>>
        GRYFFINDOR
        SLYTHERIN
        RAVENCLAW
        HUFFLEPUFF
        SIN_CASA
    }
    class Rol {
        <<enumeration>>
        VISITANTE
        AUROR
        ADMIN
    }
    class Orden {
        <<enumeration>>
        NOMBRE
        NOMBRE_DESCENDENTE
        CASA
        CASA_DESCENDENTE
        ACTUALIZADO
        RECIENTE
    }
    class Idioma {
        <<enumeration>>
        ES
        EU
        EN
    }
    Personaje *-- Varita
    Personaje *-- UbicacionMuggle
    Personaje *-- Medios
    Personaje *-- Editorial
    Personaje --> Casa
    PersonajeResumen --> Casa
    PaginaPersonajes *-- PersonajeResumen
    SobreAnuario *-- PersonajeResumen
    FiltroPersonajes --> Orden
    FiltroPersonajes --> Casa
    Sesion --> Rol
    RuntimeException <|-- ErrorApi
```

---

## B.2.5 Diagrama de secuencia: iniciar sesión y abrir el anuario

```mermaid
sequenceDiagram
    actor U as Usuario
    participant L as LoginControlador
    participant S as SesionServicio
    participant A as ApiCliente
    participant B as API del anuario
    participant N as Navegacion
    participant AC as AnuarioControlador
    U->>L: correo + clave · Entrar
    L->>S: entrar(correo, clave)
    S->>A: iniciarSesion(correo, clave)
    A->>B: POST /api/v1/auth/token
    B-->>A: access_token, rol, expires_in
    A-->>S: TokenRespuesta
    S->>A: usarToken(token)
    S-->>L: Sesion (en memoria)
    L->>N: mostrarAnuario()
    N->>AC: carga anuario.fxml
    AC->>A: listar(FiltroPersonajes.inicial())
    A->>B: GET /characters?pagina=1
    B-->>A: PaginaPersonajes
    AC-->>U: tabla y fichas
    Note over A,B: si el token caduca, Avisos.mensaje() muestra<br/>"La sesión ha caducado…" y hay que volver a entrar
```

---

## B.2.6 Diagrama de estados: conexión con el servidor (`EstadoConexion`)

```mermaid
stateDiagram-v2
    [*] --> SIN_COMPROBAR
    SIN_COMPROBAR --> CONECTANDO : Entrar / cargar datos
    CONECTANDO --> CONECTADA : el servidor responde (aunque sea con ErrorApi)
    CONECTANDO --> SIN_CONEXION : ExcepcionConexion
    SIN_CONEXION --> CONECTANDO : reintentar
    CONECTADA --> CONECTANDO : nueva carga
```

---

[Volver al Anexo B](Anexo-B-Diagramas-UML) · [Volver al inicio](Home)
