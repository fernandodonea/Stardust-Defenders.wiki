## 1. Use of Interfaces

**Requirement:**  
- Use interfaces.

**Implementation:**  
- Interfaces like `Damageable`, `Drawable`, and `Movable` are used for polymorphic behavior.

```cpp
// filepath: include/entities/entity.h
class Entity: public Drawable, public Movable
{
    //...
};
```

```cpp
// filepath: include/entities/player.h
class Player : public Entity, public Damageable
{
    //...
}
// filepath: include/entities/enemy.h
class Enemy : public Entity, public Damageable
{
    //...
}
```
Although the Projectile class is a derived class of Entity, it does not implement the Damageable interface as it does not have a health system.


## 2. Use of Virtual Functions

**Requirement:**  
- Use virtual functions.

**Implementation:**  
- Methods like `Update`, `Render`, and `LoseHp` are declared virtual and overridden in derived classes.

## 3. Rational Use of Private Methods

**Requirement:**  
- Use private methods rationally.

**Implementation:**  
- Initialization and helper functions are kept private (e.g., `_InitVariables`).
