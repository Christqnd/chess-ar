# Chess AR: ajedrez en realidad aumentada para Android

Videojuego de ajedrez completo en el que el tablero aparece sobre una mesa real gracias a la realidad aumentada: puedes moverte alrededor, mirar las piezas desde cualquier ángulo y jugar tocando la pantalla. Si el dispositivo no tiene AR, se juega en un modo 3D convencional.

> **El código es privado.** Este repositorio muestra qué hace el juego, cómo está construido y algunas pantallas. Puedo enseñar el código en un proceso de selección.

## Qué incluye

- **Reglas FIDE completas** en un motor propio y probado por separado: enroque, captura al paso, promoción, jaque mate, ahogado y tablas.
- **Rival controlado por el ordenador**, con búsqueda de jugadas y tablas de transposición (hash de Zobrist).
- **Realidad aumentada** con AR Foundation y ARCore: detección de superficies, colocación, giro y recolocación del tablero, y avisos cuando hay poca luz.
- **Modo 3D** sin AR y perfiles de calidad para distintos móviles.
- **Arte generado por código:** piezas, texturas, temas y sonidos se construyen proceduralmente, sin recursos de terceros.
- **Backend opcional** para partidas en línea: API en Quarkus con base de datos versionada con Flyway.
- **Pruebas automatizadas** en modo edición y en modo juego.

## Cómo está construido

```mermaid
flowchart TB
    subgraph juego["App Android · Unity 6 · C#"]
        direction LR
        boot["Bootstrap<br/>¿el móvil admite AR?"] --> menu["Menú principal"]
        menu --> ar["Escena AR<br/>AR Foundation + ARCore"]
        menu --> d3["Escena 3D<br/>cámara orbital"]
        ar --> partida["Partida<br/>selección, animación, sonido"]
        d3 --> partida
        partida --> ia["Rival por ordenador<br/>niveles de dificultad"]
        partida --> motor["Motor de reglas C#<br/>sin dependencias de Unity"]
        ia --> motor
    end

    subgraph servidor["Backend opcional · Java 21 · Quarkus 3"]
        direction LR
        rest["REST: cuentas JWT, salas,<br/>partidas, guardado en la nube"]
        ws["WebSocket por sala<br/>jugadas en tiempo real"]
        reglasj["Reglas en Java<br/>valida cada jugada"]
        ws --> reglasj
    end

    partida -- HTTPS --> rest
    partida -- WSS --> ws
    rest --> db[("PostgreSQL<br/>Flyway")]
    ws --> db
```

El motor de reglas es una biblioteca C# pura, con sus propias pruebas, que el juego usa como paquete local. El servidor no confía en el cliente: tiene su propia implementación de las reglas en Java y rechaza cualquier jugada ilegal.

### Colocar el tablero en realidad aumentada

```mermaid
stateDiagram-v2
    direction LR
    state "Buscando superficie" as Searching
    state "Previsualizando" as Previewing
    state "Superficie pequeña" as SurfaceTooSmall
    state "Anclando" as Anchoring
    state "Tablero colocado" as Placed

    [*] --> Searching: permiso de cámara concedido
    Searching --> Previewing: cabe el tablero
    Searching --> SurfaceTooSmall: no cabe
    SurfaceTooSmall --> Previewing
    Previewing --> Searching: se pierde la superficie
    Previewing --> Anchoring: el jugador confirma
    Anchoring --> Placed: anchor creado
    Anchoring --> Previewing: no se pudo anclar
    Placed --> Searching: recolocar o el sistema<br/>pierde el anchor
    Placed --> Placed: girar el tablero
```

Es una máquina de estados pura, separada de la escena y probada por separado. Los cambios que dependen de la detección de superficies solo se aplican si se mantienen un tiempo mínimo, para que la guía no parpadee. Sin permiso de cámara, el juego permite reintentar o abrir los ajustes de Android, y la escena AR tiene un botón para pasar al modo 3D.

## Tecnología

| Parte | Tecnología |
|---|---|
| Juego | Unity 6 (6000.3), C#, Universal Render Pipeline, Input System |
| Realidad aumentada | AR Foundation 6.3 y ARCore XR Plugin |
| Motor de reglas | Biblioteca C# propia (`src/ChessAR.Chess`) |
| Backend | Java 21, Quarkus 3, WebSocket, JWT, PostgreSQL, Flyway, Docker |

## Organización del proyecto

| Carpeta | Contenido |
|---|---|
| `Assets/` | Escenas, scripts, arte procedural y pruebas del juego |
| `src/`, `tests/` | Motor de reglas de ajedrez y sus pruebas |
| `backend/` | API de partidas en línea |
| `Documentation/` | Requisitos, arquitectura, decisiones técnicas, estrategia de pruebas y hoja de ruta |
| `Publicacion/` | Preparación para Google Play: permisos, privacidad, licencias y plan de pruebas |

## Pantallas

Capturas de una versión de prueba ejecutándose en el emulador de Android. El emulador no tiene cámara ni ARCore, así que el juego pasa al modo 3D, con las mismas reglas que en realidad aumentada.

| | | |
|---|---|---|
| ![Menú principal](capturas/01-menu.png) **Menú principal** | ![Contra la IA](capturas/02-contra-la-ia.png) **Contra la IA:** nivel y color | ![Sin AR](capturas/03-sin-ar-modo-3d.png) **Sin AR:** el juego ofrece el modo 3D |
| ![Jugadas legales](capturas/04-jugadas-legales.png) **Jugadas legales** de la pieza elegida | ![Respuesta de la IA](capturas/05-respuesta-de-la-ia.png) **Respuesta de la IA,** con su última jugada marcada | ![Tablero girado](capturas/06-tablero-girado.png) **Tablero girado** con el dedo |

## Contacto

[LinkedIn](https://www.linkedin.com/in/christian-quinde-t-87767147) · [Portafolio](https://ingdevcq.github.io/portfolio/)
