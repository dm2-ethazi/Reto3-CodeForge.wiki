# 09 · Uso de la sala 3D (Unity)

Cómo se recorre la sala de exposiciones. Instalación en [05](05-Instalacion-unity).

---

## 1. Arrancar

Abre el `.exe` de la build o pulsa **Play** en el editor con `ZonaPrincipal.unity` abierta.

**Menú de inicio** (título *CodeForge*):

- **Empezar** → entra en la sala.
- **Salir** → pide confirmación («¿Seguro que quieres salir del juego?») y cierra.

Haz **clic izquierdo** para capturar el ratón.

✅ Ves la sala en primera persona con el brazo y la varita, y el HUD de hechizos abajo.

---

## 2. Controles

| Tecla | Acción |
|---|---|
| `W` `A` `S` `D` | Moverse |
| Ratón | Mirar (vertical limitado a ±85°) |
| Clic izquierdo | Capturar el cursor |
| `Shift` izquierdo | Correr |
| `Espacio` | Saltar |
| `E` | Interactuar con un retrato o un NPC |
| `N` | Avanzar en un diálogo |
| `R` | **Revelio** |
| `F` | **Accio** |
| `L` | **Lumos** (encender/apagar) |
| `Esc` | Menú de pausa |

---

## 3. Retratos del anuario

1. Recorre la sala y **mira** un retrato: se **resalta** y aparece el indicador de interacción.
2. Pulsa **E**.
3. Se abre la **ficha**: nombre, casa, rol, descripción y retrato (con filtro **sepia**), pedidos en ese momento a la API.
4. Ciérrala para seguir.

Mientras la ficha está abierta, el **HUD se oculta**, el jugador no se mueve y los retratos animados se pausan.

✅ Los datos coinciden con los del escritorio: si cambias una ficha allí, la sala la muestra cambiada la próxima vez que la abras.

> Los retratos **animados** son vídeos reproducidos en una *Render Texture* dentro del marco.

---

## 4. NPCs

1. Acércate a un personaje (Albus, McGonagall, Nimphadora…) hasta ver el indicador.
2. Pulsa **E** para empezar a hablar.
3. **N** pasa a la siguiente frase.
4. Al terminar, el diálogo se cierra solo.

Durante la conversación no te puedes mover y el HUD se oculta.

---

## 5. Minijuego: recuperar los cuadros robados

Algunos cuadros han desaparecido de sus marcos. Para devolverlos:

| Paso | Hechizo | Tecla | Cooldown | Efecto |
|---|---|---|---|---|
| 1 | **Revelio** | `R` | 5 s | Lanza una onda que revela con un **aura** los cuadros robados cercanos (el aura dura 3 s) |
| 2 | **Accio** | `F` | 3 s | Atrae hacia ti el cuadro revelado al que apuntas (alcance 50 m) |
| 3 | — | — | — | El cuadro **vuelve a su marco original** y aparece el mensaje de recuperación |
| — | **Lumos** | `L` | — | Enciende o apaga la luz de la varita para las zonas oscuras |

El **HUD** muestra los tres hechizos: Accio y Revelio cambian de color mientras están en enfriamiento y Lumos brilla cuando está activo.

---

## 6. Menú de pausa

`Esc` abre la pausa y **congela** la simulación, los retratos y las animaciones:

| Botón | Acción |
|---|---|
| **Continuar** | Vuelve a la partida |
| **Reiniciar partida** | Recarga la sala desde el principio |
| **Salir al inicio** | Vuelve al menú de inicio |
| **Salir al escritorio** | Cierra la aplicación (con confirmación) |

---

## 7. Rendimiento

`OptimizadorEscena` limita a **60 FPS**, gestiona las sombras de forma dinámica, prioriza las luces cercanas al jugador y baja la resolución interna de URP si detecta una GPU integrada. Los vídeos de los retratos se pausan con los menús.

---

## 8. Consejos para la demo

- Comprueba antes que la API responde: abre `https://anuario-api.tailcfa8c2.ts.net/health` en el navegador.
- Edita una ficha en el escritorio y ábrela después en la sala: demuestra que los datos están centralizados.
- Enseña el ciclo **Revelio → Accio → cuadro recuperado** de una sola vez.

---

## 9. Limitaciones

- La sala **solo lee** de la API: no edita fichas.
- Sin conexión, las fichas no se rellenan (Unity no usa la caché `.anu`).
- La URL de la API está en el código (`ApiAnuario.cs`): para cambiarla hay que recompilar ([12](12-Personalizar-servidor-y-cuentas#4-unity-url-en-apianuariocs)).

---

## 10. Casos de uso

```mermaid
flowchart LR
    J((Jugador))
    API[(API del anuario)]
    subgraph Sala3D["Sala 3D"]
        C1[Recorrer la sala]
        C2[Consultar retrato]
        C3[Hablar con NPC]
        C4[Lanzar Revelio]
        C5[Lanzar Accio]
        C6[Recuperar cuadro robado]
        C7[Lumos]
        C8[Pausar / reiniciar / salir]
    end
    J --> C1 & C2 & C3 & C4 & C5 & C7 & C8
    C5 -. include .-> C6
    C2 --> API
```

Estados y maqueta del contrato:

| Estados de la sala | Wireframe |
|---|---|
| ![Diagrama de estados de Unity](img/10-estados-unity.png) | ![Wireframe de Unity](img/14-wireframe-unity.png) |

---

## Siguiente paso

- [10 · Verificación y guion de la demo](10-Verificacion-y-demo)

[Volver al índice](Home)
