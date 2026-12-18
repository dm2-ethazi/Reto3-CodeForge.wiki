# Anexo B.3 · UML de la app Android (Kotlin, MVVM)

Diagramas de la app móvil (`android/CodeForge/app/src/main/java/com/codeforge/codeforge`). Hay una sola `MainActivity` con Navigation y siete fragmentos. Cada pantalla tiene su `AndroidViewModel`; no hay framework de inyección: los ViewModel piden sus dependencias a `AnuarioApplication`. Instalación: [6.4](6.4-Instalacion-android) · Uso: [7.3](7.3-Uso-android).

---

## B.3.1 Diagrama de paquetes (capas MVVM)

```mermaid
flowchart TB
    app["raíz<br/>AnuarioApplication · MainActivity"]
    subgraph ui["ui (vista + ViewModel)"]
        auth["auth<br/>LoginFragment · LoginViewModel"]
        catalog["catalog<br/>YearbookFragment · YearbookViewModel · CharacterAdapter"]
        detail["detail<br/>DetailFragment · DetailViewModel · CharacterSheet"]
        media["media<br/>PhotoFragment · VideoFragment · MediaDraftViewModel"]
        location["location<br/>LocationFragment · LocationViewModel"]
        settings["settings<br/>SettingsFragment · SettingsViewModel"]
        common["common<br/>ApiAccessFragment · ScreenUi · UiSupport"]
    end
    subgraph data["data (modelo)"]
        repo["repository<br/>CharacterRepository · MediaRepository · CharacterPagingSource"]
        remote["remote<br/>AnuarioApi (Retrofit) · ApiProblem"]
        cache["cache<br/>AnuCache · AnuCodec"]
        session["session<br/>SessionStorage · AccountRole"]
        mediad["media<br/>MediaPolicy · LocalMedia · StreamingFileBody"]
        model["model<br/>CharacterDetail · CharacterSummary …"]
    end
    API[("API del anuario")]
    app --> ui
    ui --> repo
    ui --> session
    repo --> remote
    repo --> cache
    repo --> mediad
    remote --> model
    remote -- "HTTPS + JSON / multipart" --> API
```

---

## B.3.2 Diagrama de clases: aplicación y capa de datos

```mermaid
classDiagram
    direction LR
    class Application {
        <<Android>>
    }
    class AnuarioApplication {
        +MutableStateFlow~Long~ catalogueVersion
        +MutableSharedFlow~Unit~ networkRecovered
        +SessionStorage session
        +api() AnuarioApi
        +cache() AnuCache
        +repository() CharacterRepository
        +mediaRepository() MediaRepository
        +onServerMutation()
    }
    class AnuarioApi {
        <<interface Retrofit>>
        +login(Credentials) LoginResponse
        +health() HealthStatus
        +characters(page, tamano, q, casa, rol) CharacterPage
        +character(id) CharacterDetail
        +media(hash) ResponseBody
        +saveLocation(id, MuggleLocation) CharacterDetail
        +uploadImage(id, part) CharacterDetail
        +uploadVideo(id, part) CharacterDetail
        +cacheStatus() CacheMetadata
        +snapshot(ifNoneMatch) ResponseBody
    }
    class SessionStorage {
        <<EncryptedSharedPreferences>>
        +String baseUrl
        +String token
        +String email
        +AccountRole role
        +hasSession() boolean
        +canEdit() boolean
        +saveSession(LoginResponse)
        +changeServer(url)
        +clearSession()
    }
    class AccountRole {
        <<enumeration>>
        READER
        EDITOR
        +canEdit boolean
        +fromApi(rol)$ AccountRole
    }
    class CharacterRepository {
        +detail(id) CharacterDetail
        +page(page, size, query, house) CharacterPage
    }
    class CharacterPagingSource {
        <<PagingSource>>
        +load(params) LoadResult
    }
    class MediaRepository {
        +saveLocation(id, MuggleLocation)
        +uploadImage(id, file, progress)
        +uploadVideo(id, file, progress)
    }
    class AnuCache {
        +StateFlow~CacheUse~ use
        +read() AnuSnapshot
        +offline() AnuSnapshot
        +online()
        +useOffline() boolean
        +refresh(api, force)
    }
    class AnuCodec {
        <<object>>
        +decode(bytes) AnuSnapshot
    }
    class MediaPolicy {
        <<object>>
        +image(mime, size, width, height)
        +video(mime, size, durationMillis, width, height)
        +location(lat, lon, place) MuggleLocation
    }
    class StreamingFileBody {
        <<RequestBody>>
    }
    class RequestController~T~ {
        +StateFlow~ScreenState~ state
        +load(block)
        +cancel()
    }
    class ScreenState~T~ {
        <<data class>>
        +T data
        +boolean loading
        +String error
    }

    Application <|-- AnuarioApplication
    AnuarioApplication *-- SessionStorage
    AnuarioApplication *-- AnuarioApi
    AnuarioApplication *-- AnuCache
    AnuarioApplication *-- CharacterRepository
    AnuarioApplication *-- MediaRepository
    SessionStorage --> AccountRole
    CharacterRepository --> AnuarioApi
    CharacterRepository --> AnuCache : sin conexión
    CharacterPagingSource --> CharacterRepository
    MediaRepository --> AnuarioApi
    MediaRepository ..> MediaPolicy : valida antes de subir
    MediaRepository ..> StreamingFileBody
    AnuCache ..> AnuCodec : MessagePack .anu
    RequestController --> ScreenState
```

---

## B.3.3 Diagrama de clases: vistas y ViewModels

```mermaid
classDiagram
    direction LR
    class MainActivity {
        NavHostFragment · nav_graph
    }
    class Fragment {
        <<AndroidX>>
    }
    class ApiAccessFragment {
        <<abstract>>
        #withApiAccess(action)
    }
    class LoginFragment
    class YearbookFragment
    class DetailFragment
    class PhotoFragment
    class VideoFragment
    class LocationFragment
    class SettingsFragment
    class AndroidViewModel {
        <<AndroidX>>
    }
    class LoginViewModel {
        +StateFlow~LoginState~ state
        +login(email, password)
    }
    class YearbookViewModel {
        +StateFlow query
        +StateFlow house
        +Flow~PagingData~ characters
        +search(value)
        +filter(house)
    }
    class DetailViewModel {
        -SavedStateHandle characterId
        +StateFlow~ScreenState~ state
        +refresh()
    }
    class MediaDraftViewModel {
        +StateFlow selected
        +StateFlow~DraftOperation~ operation
        +select(file)
        +importMedia(uri, video)
        +uploadImage()
        +uploadVideo()
        +cancelOperation()
    }
    class LocationViewModel {
        +StateFlow~LocationDraft~ draft
        +update(field, value)
        +coordinates(lat, lon, accuracy)
        +save()
    }
    class SettingsViewModel {
        +StateFlow health
        +checkHealth()
        +save(value)
    }

    Fragment <|-- ApiAccessFragment
    Fragment <|-- SettingsFragment
    ApiAccessFragment <|-- LoginFragment
    ApiAccessFragment <|-- YearbookFragment
    ApiAccessFragment <|-- DetailFragment
    ApiAccessFragment <|-- PhotoFragment
    ApiAccessFragment <|-- VideoFragment
    ApiAccessFragment <|-- LocationFragment
    AndroidViewModel <|-- LoginViewModel
    AndroidViewModel <|-- YearbookViewModel
    AndroidViewModel <|-- DetailViewModel
    AndroidViewModel <|-- MediaDraftViewModel
    AndroidViewModel <|-- LocationViewModel
    AndroidViewModel <|-- SettingsViewModel
    MainActivity o-- Fragment : NavHost
    LoginFragment --> LoginViewModel : by viewModels()
    YearbookFragment --> YearbookViewModel
    DetailFragment --> DetailViewModel
    PhotoFragment --> MediaDraftViewModel
    VideoFragment --> MediaDraftViewModel
    LocationFragment --> LocationViewModel
    SettingsFragment --> SettingsViewModel
    LoginViewModel ..> SessionStorage
    YearbookViewModel ..> CharacterPagingSource
    DetailViewModel ..> RequestController
    DetailViewModel ..> CharacterRepository
    MediaDraftViewModel ..> MediaRepository
    LocationViewModel ..> MediaRepository
    SettingsViewModel ..> AnuarioApi : health()
```

Los métodos públicos de los ViewModel están resumidos: el diagrama muestra el estado que exponen (`StateFlow`) y la acción principal de cada pantalla.

---

## B.3.4 Diagrama de estados: navegación entre pantallas (`nav_graph`)

```mermaid
stateDiagram-v2
    [*] --> Login
    Login --> Anuario : entrar o consultar como visitante (pila vaciada)
    Login --> Ajustes : icono de ajustes
    Anuario --> Detalle : toca una ficha (characterId)
    Anuario --> Ajustes
    Anuario --> Login : cerrar sesión (pila vaciada)
    Detalle --> Foto : solo EDITOR
    Detalle --> Video : solo EDITOR
    Detalle --> Ubicacion : solo EDITOR
    Detalle --> Ajustes
    Foto --> Detalle : atrás o subida terminada
    Video --> Detalle : atrás o subida terminada
    Ubicacion --> Detalle : atrás o guardado
    Ajustes --> Login : servidor cambiado (pila vaciada)
    Ajustes --> [*] : atrás
```

---

## B.3.5 Diagrama de secuencia: subir el autorretrato

```mermaid
sequenceDiagram
    actor U as Editor
    participant F as PhotoFragment
    participant VM as MediaDraftViewModel
    participant MR as MediaRepository
    participant P as MediaPolicy
    participant API as AnuarioApi
    participant B as API del anuario
    U->>F: Sacar foto (CameraX) o Elegir de la galería
    F->>VM: selected = archivo
    U->>F: Confirmar y subir foto
    F->>VM: uploadImage()
    VM->>MR: uploadImage(id, archivo, progreso)
    MR->>P: image(mime, size, width, height)
    P-->>MR: válida (si no, MediaRejected)
    MR->>API: uploadImage(id, multipart StreamingFileBody)
    API->>B: POST /characters/{id}/imagen (Bearer)
    B-->>API: 201 ficha actualizada
    API-->>MR: CharacterDetail
    MR-->>VM: éxito
    VM->>VM: AnuarioApplication.onServerMutation()
    VM-->>F: operation = terminada
    F-->>U: vuelve al detalle con la foto nueva
```

---

[Volver al Anexo B](Anexo-B-Diagramas-UML) · [Volver al inicio](Home)
