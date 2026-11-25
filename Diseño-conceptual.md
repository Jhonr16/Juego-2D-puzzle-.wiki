```mermaid
classDiagram
    direction TB

    namespace puzzle {
        class Main {
            +main() void$
        }
    }

    namespace database {
        class DatabaseManager {
            -String DEFAULT_HOST$
            -String DEFAULT_PORT$
            -String DEFAULT_DB$
            -String DEFAULT_USER$
            -String DEFAULT_PASSWORD$
            -String DEFAULT_SSLMODE$
            -String DEFAULT_CHANNEL_BINDING$
            -String jdbcUrl
            -String dbUser
            -String dbPassword
            +DatabaseManager()
            -getEnvOrDefault(String key, String fallback) String
            -getConnection() Connection
            -initTable() void
            +saveRecord(TimeRecord record) boolean
            +getTopRecords(int limit) List~TimeRecord~
        }
    }

    namespace level {
        class LevelFactory {
            +createLevels() List~LevelData~$
        }
    }

    namespace model {
        class MovementPattern {
            <<enumeration>>
            VERTICAL
            HORIZONTAL
            CIRCLE
        }

        class TimeRecord {
            -String playerName
            -int levelsCompleted
            -double elapsedSeconds
            -int deaths
            +TimeRecord()
            +TimeRecord(String playerName, int levelsCompleted, double elapsedSeconds, int deaths)
        }

        class Player {
            -double x
            -double y
            -int size
            -double speed
            -int keysCollected
            +Player(double x, double y, int size, double speed)
            +getBounds() Rectangle
            +reset(double startX, double startY) void
        }

        class Enemy {
            -int ARENA_MIN_X$
            -int ARENA_MAX_X$
            -int ARENA_MIN_Y$
            -int ARENA_MAX_Y$
            -double x
            -double y
            -int size
            -double dx
            -double dy
            -double minX
            -double maxX
            -double minY
            -double maxY
            -MovementPattern pattern
            -double centerX
            -double centerY
            -double radius
            -double angle
            -double angularSpeed
            -double safeSpawnX
            -double safeSpawnY
            -double safeSpawnRadius
            -boolean hasSafeSpawn
            +Enemy(double x, double y, int size, double dx, double dy, double minX, double maxX, double minY, double maxY)
            +horizontal(double x, double y, int size, double speed) Enemy$
            +vertical(double x, double y, int size, double speed) Enemy$
            +circle(double centerX, double centerY, int size, double radius, double startAngle, double angularSpeed) Enemy$
            +setSafeSpawn(double spawnX, double spawnY, double radius) void
            -isInsideSafeSpawn(double testX, double testY) boolean
            +update(Player player, List~Wall~ walls) void
            -collidesWithWalls(double testX, double testY, List~Wall~ walls) boolean
            +getBounds() Rectangle
        }

        class KeyItem {
            -int x
            -int y
            -int size
            -boolean collected
            +KeyItem(int x, int y, int size)
            +getBounds() Rectangle
        }

        class Wall {
            -int x
            -int y
            -int width
            -int height
            +Wall(int x, int y, int width, int height)
            +getBounds() Rectangle
        }

        class GoalZone {
            -int x
            -int y
            -int width
            -int height
            +GoalZone(int x, int y, int width, int height)
            +getBounds() Rectangle
        }

        class LevelData {
            -int levelNumber
            -String name
            -String hint
            -double startX
            -double startY
            -GoalZone goal
            -boolean returnToStartGoal
            -List~KeyItem~ keys
            -List~Enemy~ enemies
            -List~Wall~ walls
            +LevelData(int levelNumber, String name, String hint, double startX, double startY, GoalZone goal, boolean returnToStartGoal, List~KeyItem~ keys, List~Enemy~ enemies, List~Wall~ walls)
        }
    }

    namespace ui {
        class GameFrame {
            -String START_VIEW$
            -String GAME_VIEW$
            -CardLayout cardLayout
            -JPanel containerPanel
            -DatabaseManager dbManager
            -StartPanel startPanel
            -GamePanel currentGamePanel
            +GameFrame()
            -showGame() void
            -showStart() void
            +main(String[] args) void$
        }

        class StartPanel {
            -DatabaseManager dbManager
            -Runnable onStartGame
            -JTextArea leaderboardArea
            +StartPanel(DatabaseManager dbManager, Runnable onStartGame)
            +refreshRecords() void
        }

        class GamePanel {
            -int ARENA_X$
            -int ARENA_Y$
            -int ARENA_WIDTH$
            -int ARENA_HEIGHT$
            -List~LevelData~ levels
            -DatabaseManager dbManager
            -Runnable onBackToMenu
            -Set~Integer~ pressedKeys
            -int currentLevelIndex
            -Player player
            -LevelData currentLevel
            -int deaths
            -long startTimeMillis
            -boolean finishedAllLevels
            -Timer timer
            +GamePanel(DatabaseManager dbManager, Runnable onBackToMenu)
            -loadLevel(int index) void
            -setupInput() void
            +actionPerformed(ActionEvent e) void
            -updatePlayer() void
            -updateEnemies() void
            -getStartZoneBounds() Rectangle
            -checkCollisions() void
            -advanceLevelOrWin() void
            -handleVictory() void
            #paintComponent(Graphics g) void
        }
    }

    GameFrame *-- DatabaseManager : owns
    GameFrame *-- StartPanel : owns
    GameFrame o-- GamePanel : manages active view

    StartPanel --> DatabaseManager : queries top records
    StartPanel ..> TimeRecord : displays

    GamePanel --> DatabaseManager : saves & fetches records
    GamePanel ..> LevelFactory : loads levels
    GamePanel *-- Player : owns
    GamePanel o-- LevelData : active & level list
    GamePanel ..> TimeRecord : creates on victory

    LevelFactory ..> LevelData : builds
    LevelFactory ..> GoalZone : creates
    LevelFactory ..> KeyItem : creates
    LevelFactory ..> Enemy : creates
    LevelFactory ..> Wall : creates

    LevelData *-- GoalZone : has goal
    LevelData *-- KeyItem : contains 0..*
    LevelData *-- Enemy : contains 0..*
    LevelData *-- Wall : contains 0..*

    Enemy --> MovementPattern : uses
    Enemy ..> Player : update context
    Enemy ..> Wall : checks collision
```