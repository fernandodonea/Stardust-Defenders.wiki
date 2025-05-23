# Stardust Defenders Wiki

Welcome to the **Stardust Defenders** wiki!  
This project is a classic-style space shooter built with C++ and SFML, designed to demonstrate object-oriented programming (OOP) principles.

In **Stardust Defenders**, you pilot a spaceship through an endless field of asteroids and enemies.  
Your objective is to survive as long as possible while racking up the highest score you can.

---
## 🛠️ Main Features

- **Player Controls:** Move with W, A, S, D; shoot with Space.
- **Combat System:** Bullets, enemy collisions, and scoring.
- **Enemy System:** Multiple enemy types, continuous spawning, and collision detection.
- **GUI:** Score, health bar, and game over screen.
- **Resource Management:** Centralized loading and access to textures and fonts.
- **Modular Managers:** Each system (input, combat, world, etc.) is handled by a dedicated manager class.
---


## 📋 Controls

| Action      | Key        |
|-------------|------------|
| Move Up     | W          |
| Move Down   | S          |
| Move Left   | A          |
| Move Right  | D          |
| Shoot       | Space      |
| Exit Game   | ESC        |

---
## 📦 Class Hierarchy
```
Entity (Abstract Base Class)
├── Player
├── Projectile (Abstract)
│   ├── PlayerBullet
│   └── BossBullet //TODO
└── Enemy (Abstract)
    ├── BasicEnemy
    ├── FastEnemy
    ├── TankEnemy
    └── Boss //TODO
```
```
Manager Classes
├── WindowManager
├── ResourceManager
├── GuiManager
├── PlayerManager
├── EnemyManager
├── BulletManager
├── CombatManager
├── InputManager
└── WorldManager
```

## Class hierarchy
```
Entity (Abstract Base Class)
├── Player
├── Projectile (Abstract)
│   ├── PlayerBullet
│   └── BossBullet //TODO
└── Enemy (Abstract)
    ├── BasicEnemy
    ├── FastEnemy
    ├── TankEnemy
    └── Boss //TODO
```
```
Manager Classes
├── WindowManager
├── ResourceManager
├── GuiManager
├── PlayerManager
├── EnemyManager
├── BulletManager
├── CombatManager
├── InputManager
└── WorldManager

```

## Manager Classes

- **WindowManager**: Manages the game window and window-related events.

- **ResourceManager**: Loads, stores, and provides access to textures and fonts.

- **GuiManager**: Handles all GUI elements (score, health bar, game over screen).

- **PlayerManager**: Manages the player entity, movement, and world collision.

- **EnemyManager**: Spawns, updates, and removes enemies.

- **BulletManager**: Creates, updates, and deletes bullets.

- **CombatManager**: Handles all combat logic (player-enemy and bullet-enemy collisions).

- **InputManager**: Processes player input for movement, shooting.

- **WorldManager**: Manages the world background and global game variables (score, etc.).


## 📁 Project Structure

- **src/**: Source code files
- **include/**: Header files
- **resources/**: Game assets (textures, fonts, etc.)
- **bin/**: Compiled binaries (ignored in git)

---