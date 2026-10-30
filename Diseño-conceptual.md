# Diagrama de Clases UML - Pixel Maze 

Se presenta el diagrama de clases que estructura la arquitectura del sistema bajo los principios de la Programación Orientada a Objetos, herencia, polimorfismo y diseño modular.

## Diagrama

```mermaid
classDiagram
    direction TB

    class Juego {
        - JFrame ventana
        - BucleJuego bucleJuego
        - GestorEstadosJuego gestorEstados
        + main(String[] args)
        + inicializar()
        + iniciar()
    }

    class BucleJuego {
        - boolean enEjecucion
        - final int FPS_OBJETIVO
        + run()
        - actualizar()
        - renderizar()
    }

    class GestorEstadosJuego {
        - EstadoJuego estadoActual
        - Nivel nivelActual
        + cambiarEstado(EstadoJuego estado)
        + actualizar()
        + renderizar(Graphics g)
    }

    class GestorEntrada {
        - boolean arriba, abajo, izquierda, derecha
        + keyPressed(KeyEvent e)
        + keyReleased(KeyEvent e)
        + obtenerDireccion() Point
    }

    class Entidad {
        # double x
        # double y
        # int ancho
        # int alto
        # Rectangle limites
        + actualizar()*
        + renderizar(Graphics g)*
        + obtenerLimites() Rectangle
    }

    class Jugador {
        - int vidas
        - int muertes
        + mover(double dx, double dy, List~Pared~ paredes)
        + reaparecer(Point puntoControl)
    }

    class Enemigo {
        - double velocidad
        - List~Point~ rutas
        - int indiceRutaActual
        + actualizarPatron()
    }

    class Coleccionable {
        - boolean esRecolectado
        + verificarRecoleccion(Jugador jugador)
    }

    class Nivel {
        - int idNivel
        - Point puntoSpawn
        - Rectangle zonaMeta
        - List~Pared~ paredes
        - List~Enemigo~ enemigos
        - List~Coleccionable~ coleccionables
        + cargarNivel(int id)
        + estaCompletado() boolean
    }

    class Pared {
        - int x, y, ancho, alto
        + renderizar(Graphics g)
    }

    class GestorColisiones {
        + verificarAABB(Rectangle r1, Rectangle r2) boolean
        + gestionarColisiones(Jugador jugador, Nivel nivel)
    }

    class HUD {
        - Font fuente
        + dibujarHUD(Graphics g, Jugador jugador, Nivel nivel, Estadisticas estadisticas)
    }

    class Estadisticas {
        - long tiempoInicio
        - long tiempoTotal
        - int conteoMuertes
        + registrarMuerte()
        + obtenerResumen() String
    }

    class CargadorNivel {
        + static Nivel cargarDesdeArchivo(String rutaArchivo)
    }

    class ModuloReglas {
        - String textoInstrucciones
        + mostrarReglas()
    }

    Entidad <|-- Jugador
    Entidad <|-- Enemigo
    Entidad <|-- Coleccionable
    Juego --> BucleJuego
    Juego --> GestorEstadosJuego
    GestorEstadosJuego --> Nivel
    GestorEstadosJuego --> GestorEntrada
    Nivel *-- Pared
    Nivel *-- Enemigo
    Nivel *-- Coleccionable
    GestorColisiones ..> Jugador
    GestorColisiones ..> Nivel
    HUD ..> Jugador
    HUD ..> Estadisticas
    CargadorNivel ..> Nivel
    ModuloReglas ..> Juego