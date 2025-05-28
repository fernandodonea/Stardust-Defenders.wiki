
**Requirement:**  
- The project should contain 10+ classes.  
- Each class should have its header (.h) and source (.cpp) files.

**Implementation:**  
The project is organized into folders such as `include/entities`, `include/managers`, etc. Each main concept is encapsulated in its own class.

## Hierarchy of Classes
```
Damageable (Interface)
├── Player
└── Enemy

Drawable (Interface)
└── Entity

Movable (Interface)
└── Entity
```
```
Entity (Abstract Base Class)
├── Player
├── Projectile
│   ├── PlayerBullet
│   └── BossBullet
└── Enemy
    ├── Asteroid (normal, fast, tank)
    └── Alien 
```
```
Manager Classes
├── WindowManager
├── ResourceManager
├── GuiManager
├── PlayerManager
├── EnemyManager
├── ProjectileManager
├── CombatManager
├── InputManager
└── WorldManager
```
## Class Explanations

### Entities
- **Entity (Abstract Base Class):** Provides common properties (sprite, texture, movement speed) and functions (GetPosition, GetBounds, SetPosition, Move, Render) with a pure virtual Update to be implemented by derived classes.
- **Player:** Inherits from Entity and implements player-specific attributes (HP, attack cooldown) and functions (Update, UpdateAttack, CanAttack, LoseHp) to manage the player’s state.
- **Projectile:** Inherits from Entity, defines attributes like m_damage and m_direction, and implements functions such as IsOutOfScreen and Update for projectile behavior.
- **PlayerBullet:** Inherits from Projectile and specializes bullet behavior for the player, initializing movement speed and damage.
- **BossBullet:** Inherits from Projectile and is configured for special projectile behavior used by boss enemies.
- **Enemy:** Inherits from Entity and contains properties (m_type, HP, damage, points, size) and functions (LoseHp, Update) common to all enemy types.
- **Asteroid** A subtype of Enemy that represents asteroids in the game, inheriting from Enemy and implementing specific behavior for asteroid movement and collision. The asteroids ca be basic, fast, or tank types, each with different attributes and behaviors.
- **Alien:** A subtype of Enemy that implements additional functions (Attack, DecideNextMove, MoveToTarget, Update with a laser texture parameter) to perform specialized attacks.

### Managers
- **WindowManager:** Handles creation and management of the SFML RenderWindow, including event polling and window property configuration.
- **ResourceManager:** Loads and provides access to textures and fonts via internal maps and getter functions.
- **GuiManager:** Manages the display of text elements (points, game over) and health bars, updating and rendering the GUI components.
- **PlayerManager:** Maintains and updates the player instance, including checking for world collisions and updating player-specific actions.
- **EnemyManager:** Manages enemy spawning, updates, removal on world collision, and random enemy type selection based on game state.
- **ProjectileManager:** Manages the lifecycle of projectiles by handling their creation (PlayerShoot, AlienShoot), updating, and deletion when they exit the screen.
- **CombatManager:** Orchestrates collision detection and damage calculations between the player, enemies, and projectiles.
- **InputManager:** Processes player input by mapping keyboard events to movement and attack commands, and delegates bullet creation to the ProjectileManager.
- **WorldManager:** Manages the game’s background sprite and score (points), and provides functions to render the world environment.