# Proyecto No Way Out

Juego 2D de precisión y resolución de acertijos, desarrollado en **Java** e inspirado en el estilo clásico de *The World's Hardest Game*. El jugador controla un cuadrado azul dentro de una arena con muros, esquiva enemigos que patrullan sin parar, recoge todas las monedas del nivel y llega a la zona de meta (verde). Cada choque con un enemigo reinicia el nivel y suma una muerte.

El sistema gestiona el movimiento en tiempo real mediante eventos de teclado y un bucle de juego (~60 FPS), la detección de colisiones (jugador–muros, jugador–enemigos, jugador–monedas y enemigos–muros), el contador de muertes y el tiempo total. Al terminar los 12 niveles se guarda el récord (nombre, tiempo y muertes) en una base de datos PostgreSQL en la nube (Neon) y se muestra el Top 5 de mejores tiempos.

---

## Cómo se juega

| Tecla | Acción |
|---|---|
| `W A S D` o flechas | Mover al jugador |
| `R` | Reiniciar el nivel actual |
| `P` | Pausar / continuar (el tiempo no corre en pausa) |
| `ESC` | Volver al menú |

### Reglas

1. Recoge **todas las monedas** del nivel: la meta solo se activa (cambia a verde claro) cuando las tienes todas.
2. Tocar un enemigo rojo te devuelve al inicio del nivel y suma +1 muerte.
3. **Niveles "troll"** (3, 6 y 10): después de recoger las monedas debes **volver a tu zona de inicio**, no a la meta.
4. Son **12 niveles** de dificultad progresiva. El récord es el menor tiempo total para completarlos todos.

---

## Componentes técnicos

* **Lenguaje:** Java 21
* **Interfaz gráfica / gráficos 2D:** Swing y Java 2D (`JFrame`, `JPanel`, `Graphics2D`, `javax.swing.Timer`)
* **Construcción:** Maven (con Lombok para getters y setters)
* **Persistencia:** PostgreSQL en Neon vía JDBC; las consultas se ejecutan fuera del hilo de la interfaz con `SwingWorker` para no congelar la ventana
* **Paradigma:** Programación Orientada a Objetos
* **Estados del juego:** Menú → Jugando ⇄ Pausa → Victoria (guardado de récord). No existe "Game Over": como en el juego original, morir reinicia el nivel y se cuenta en el marcador.
* **Estructuras de datos:** `List` (`ArrayList` / `List.of`) para niveles, enemigos, muros y monedas; `Set` (`HashSet`) para las teclas presionadas; `Rectangle.intersects` para las colisiones.

### Pilares de la POO aplicados

* **Encapsulamiento:** atributos privados o protegidos, accedidos mediante getters y setters.
* **Abstracción:** la clase abstracta `Enemy` y la interfaz `Collidable` definen *qué* hace una entidad sin decir *cómo*.
* **Herencia:** `LinearEnemy`, `OscillatingEnemy` y `OrbitingEnemy` extienden `Enemy`; `Player`, `Wall`, `GoalZone` y `KeyItem` implementan `Collidable`.
* **Polimorfismo:** `GamePanel` recorre una `List<Enemy>` y llama a `update()` y `onWallHit()` sin saber qué tipo de enemigo es; cada subclase responde a su manera.

### Arquitectura, principios de diseño y patrones

* **Organización por paquetes:** `model` (entidades), `level` (construcción de niveles), `ui` (ventanas y bucle de juego) y `database` (persistencia).
* **Abierto/Cerrado:** agregar un tipo de enemigo nuevo es crear una subclase de `Enemy`; no hay que tocar `GamePanel`.
* **Sustitución de Liskov:** cualquier `Enemy` puede usarse donde se espera un `Enemy`.
* **Segregación de interfaces:** `Collidable` es una interfaz mínima (un solo método).
* **Responsabilidad única (parcial):** cada paquete tiene un rol claro, pero `GamePanel` todavía reúne entrada, lógica y dibujo (ver *Trabajo futuro*).
* **Patrones:** *Fábrica estática* (`LevelFactory.createLevels()` construye todos los niveles) y comportamiento intercambiable por polimorfismo, afín al patrón *Strategy*, en el movimiento de los enemigos.

---

## Tipos de enemigos

| Clase | Movimiento |
|---|---|
| `LinearEnemy` | Va y viene en línea recta entre unos límites y rebota contra los muros |
| `OscillatingEnemy` | Oscila de forma sinusoidal alrededor de un punto |
| `OrbitingEnemy` | Gira en círculo alrededor de un centro |

---
