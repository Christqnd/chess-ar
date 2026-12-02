# Chess AR: ajedrez en realidad aumentada para Android

Videojuego de ajedrez completo en el que el tablero aparece sobre una mesa real gracias a la realidad aumentada: puedes moverte alrededor, mirar las piezas desde cualquier ángulo y jugar tocando la pantalla. Si el dispositivo no tiene AR, se juega en un modo 3D convencional.

> **El código es privado.** Este repositorio muestra qué hace el juego y cómo está construido. Puedo enseñar el código en un proceso de selección.

## Qué incluye

- **Reglas FIDE completas** en un motor propio y probado por separado: enroque, captura al paso, promoción, jaque mate, ahogado y tablas.
- **Rival controlado por el ordenador**, con búsqueda de jugadas y tablas de transposición (hash de Zobrist).
- **Realidad aumentada** con AR Foundation y ARCore: detección de superficies, colocación, giro y recolocación del tablero, y avisos cuando hay poca luz.
- **Modo 3D** sin AR y perfiles de calidad para distintos móviles.
- **Arte generado por código:** piezas, texturas, temas y sonidos se construyen proceduralmente, sin recursos de terceros.
- **Backend opcional** para partidas en línea: API en Quarkus con base de datos versionada con Flyway.
- **Pruebas automatizadas** en modo edición y en modo juego.

## Tecnología

| Parte | Tecnología |
|---|---|
| Juego | Unity 6 (6000.3), C#, Universal Render Pipeline, Input System |
| Realidad aumentada | AR Foundation 6.3 y ARCore XR Plugin |
| Motor de reglas | Biblioteca C# propia (`src/ChessAR.Chess`) |
| Backend | Java 21, Quarkus 3, PostgreSQL, Flyway, Docker |

## Organización del proyecto

| Carpeta | Contenido |
|---|---|
| `Assets/` | Escenas, scripts, arte procedural y pruebas del juego |
| `src/`, `tests/` | Motor de reglas de ajedrez y sus pruebas |
| `backend/` | API de partidas en línea |
| `Documentation/` | Requisitos, arquitectura, decisiones técnicas, estrategia de pruebas y hoja de ruta |
| `Publicacion/` | Preparación para Google Play: permisos, privacidad, licencias y plan de pruebas |

## Contacto

[LinkedIn](https://www.linkedin.com/in/christian-quinde-t-87767147) · [Portafolio](https://ingdevcq.github.io/portfolio/)
