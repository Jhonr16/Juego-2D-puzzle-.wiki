# Proyecto No Way Out

Juego 2D de precisión y resolución de acertijos, desarrollado en **Java** e inspirado en el estilo clásico de *The World's Hardest Game*. El jugador controla un cuadrado azul dentro de una arena con muros, esquiva enemigos rojos que patrullan sin parar, recoge todas las monedas del nivel y llega a la zona de salida (o regresa al inicio cuando el nivel es de retorno/señuelo). Cada choque con un enemigo reinicia el nivel y suma una muerte.

El sistema gestiona el movimiento en tiempo real mediante eventos de teclado y un bucle de juego con `javax.swing.Timer`, la detección de colisiones (jugador–muros, jugador–enemigos, jugador–monedas, salida/retorno y enemigos–muros/límites/zona segura), el contador de muertes y el tiempo total. Al completar los 12 niveles se guarda el récord (nombre, niveles completados, tiempo y muertes) en una base de datos PostgreSQL en la nube (Neon) y se muestra el Top 5 de mejores tiempos.

---

## Cómo se juega

| Tecla | Acción |
|---|---|
| `W A S D` o flechas | Mover al jugador |
| `R` | Reiniciar el nivel actual |
| `ESC` | Volver al menú principal |

### Reglas

1. Recoge **todas las monedas** del nivel: la salida correspondiente se ilumina en verde claro cuando las tienes todas.
2. En algunos niveles especiales (`No Way Out`), tras recoger las monedas la salida real es tu zona de inicio en lugar de la zona derecha.
3. Tocar un enemigo rojo te devuelve al inicio del nivel y suma **+1 muerte**.
4. Son **12 niveles** de dificultad progresiva. El récord se ordena por menor tiempo total y menos muertes para completarlos todos.

---

## Componentes técnicos

- **Lenguaje:** Java
- **Interfaz gráfica / gráficos 2D:** Swing y Java 2D (`JFrame`, `JPanel`, `CardLayout`, `Graphics2D`, `javax.swing.Timer`)
- **Construcción:** Maven (con Lombok para getters, setters y constructores)
- **Persistencia:** PostgreSQL en Neon vía JDBC (`DriverManager`, `PreparedStatement`, `ResultSet`) con SSL y variables de entorno (`PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD`, `PGSSLMODE`, `PGCHANNELBINDING`)
- **Paradigma:** Programación Orientada a Objetos
- **Estados del juego:** Menú (`StartPanel`) → Jugando (`GamePanel`) → Victoria (guardado y consulta de récord en Neon). No existe "Game Over": morir reinicia el nivel y suma en el contador de muertes.
- **Estructuras de datos:** `List` (`ArrayList` / `List.of`) para niveles, enemigos, muros y monedas; `Set` (`HashSet`) para las teclas presionadas; `Rectangle.intersects` para las colisiones.

### Pilares de la POO aplicados

- **Encapsulamiento:** atributos privados en las clases del modelo (`Player`, `Enemy`, `KeyItem`, `Wall`, `GoalZone`, `LevelData`, `TimeRecord`) y en `DatabaseManager` / paneles de `ui`, con acceso controlado mediante getters y setters.
- **Abstracción y modelado del dominio:** las clases de `model` representan los elementos del juego y sus áreas de colisión (`getBounds()`), mientras `Enemy` abstrae el movimiento según `MovementPattern` (`HORIZONTAL`, `VERTICAL`, `CIRCLE`) y el radio de spawn seguro.
- **Composición y agregación:** `GameFrame` gestiona las vistas con `CardLayout` y `DatabaseManager`; `LevelData` agrupa muros, monedas, enemigos y zona de meta de cada nivel; `GamePanel` coordina al jugador, el nivel activo y el bucle del juego.
- **Polimorfismo:** `GamePanel` recorre una `List<Enemy>` y delega el comportamiento de cada enemigo llamando a `enemy.update(player, currentLevel.getWalls())`, resolviendo cada patrón de movimiento de forma distinta según su `MovementPattern`.

### Arquitectura, principios de diseño y patrones

- **Organización por paquetes:** `ui` (`GameFrame`, `StartPanel`, `GamePanel`), `model` (`Player`, `Enemy`, `MovementPattern`, `KeyItem`, `Wall`, `GoalZone`, `LevelData`, `TimeRecord`), `level` (`LevelFactory`), `database` (`DatabaseManager`) y `puzzle` (`Main`).
- **Gestión de vistas sin fugas:** `GameFrame` utiliza `CardLayout` y limpia/reemplaza la instancia activa de `GamePanel` al cambiar de vista, devolviendo el foco de teclado al componente activo.
- **Patrones:** *Factory Method / Fábrica estática* (`LevelFactory.createLevels()` y métodos de creación `Enemy.horizontal`, `Enemy.vertical`, `Enemy.circle`) para construir niveles y enemigos, junto con selección de comportamiento de movimiento por patrón (`MovementPattern`).

---

## Patrones de movimiento de enemigos

| Patrón (`MovementPattern`) | Movimiento |
|---|---|
| `HORIZONTAL` | Se desplaza horizontalmente entre límites y rebota ante muros, bordes o zona segura |
| `VERTICAL` | Se desplaza verticalmente entre límites y rebota ante muros, bordes o zona segura |
| `CIRCLE` | Gira en órbita circular alrededor de un centro (`centerX`, `centerY`) con radio y velocidad angular |
