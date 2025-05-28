## 1. Member Instance of Another Class

**Requirement:**  
- A class contains as a member an instance of another class.

**Implementation:**  
- `Player Mangager` contains an instance of `Player` as a member to manage player-related functionality.

```cpp
// filepath: include/managers/player_manager.h
class PlayerManager
{
    private:
        Player* m_player;
    
    public:
        //...
};
```

## 2. Static Members

**Requirement:**  
- A class has one or more static members.

**Implementation:**  
- `Asteroid` uses a static member to count destroyed asteroids by the player.

```cpp
// filepath: include/entities/asteroids.h
class Asteroid : public Entity
{
    private:
        static int m_destroyed_asteroids;
    
    public:
        //...
        static void IncrementAsteroidsDestroyed();
};
```
