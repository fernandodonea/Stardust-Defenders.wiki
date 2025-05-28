# OOP Principles

## 1. Abstraction

**Requirement:**  
- Demonstrate abstraction by defining abstract classes or interfaces.

**Implementation:**  
- An abstract base class `Entity` is defined. It provides a common interface for all game objects that must implement the `update()` method.

**Example:**  
```cpp
// filepath: include/entities/entity.h
class Entity
{
    protected:
        /* ....*/
        virtual void _InitVariables()=0;
    
    public:
        /* ... */      
        virtual void Update() = 0;

};
```
Every concrete class (like `Player`, `Enemy`, etc.) implements the `update()` method.





## 2. Inheritance

**Requirement:**  
- Use inheritance to create hierarchies.

**Implementation:**  
- The project defines a common abstract base class named `Entity` that encapsulates shared properties and functions.  
- Concrete classes such as `Player`, `Enemy`, and `Projectile` derive from `Entity`, inheriting common behavior while adding their specific implementations.

**Example:**  
```cpp
// filepath: include/entities/player.h
class Player: public Entity
{
    //...
}
```
```cpp
// filepath: include/entities/asteroid.h
class Asteroid: public Enemy
{
    //...
}
```


## 3. Polymorphism

**Requirement:**  
- Allow polymorphic behavior using base class pointers or references.

**Implementation:**  
- `Entity` base class, enables the derived to call the `update()` method without knowing the concrete type.  
- `Enemy` type vector stores pointers to derived classes like `Asteroid` and `Alien`.
- `Enemy` type vector stores pointers to derived classes like `Asteroid` and `Alien`.
- This design allows each derived class (e.g., `Asteroid`, `Alien`) to override `update()` and provide specialized behavior, which is then executed correctly at runtime.

**Example:** 

```cpp
// filepath: include/managers/enemy_manager.h
class EnemyManager
{
    private:
        std::vector<Enemy*> m_enemies;
    public:
        //...
}
```
```cpp
// filepath: src/managers/enemy_manager.cpp
void EnemyManager::SpawnEnemies(sf::RenderWindow *window)
{
    if(AlienAlive())
        return;

    int destroyed=Asteroid::GetAsteroidsDestroyed();
    if (destroyed - m_last_alien_spawn_kill_count >= 10 && destroyed > 0)
    {   
        //Spawn an alien in the std::vector<Enemy*> m_enemies;
        SpawnAlien(window);
        m_last_alien_spawn_kill_count = destroyed;
        return;
    }

    //Spawsn asteroids in the std::vector<Enemy*> m_enemies;
    SpawnAsteroids(window);
}
```
```cpp
// filepath: src/managers/enemy_manager.cpp
void EnemyManager::Update(sf:: RenderWindow *window,sf::Texture* alien_laser_texture)
{
    for (auto* enemy : m_enemies) 
    {
        Alien* alien = dynamic_cast<Alien*>(enemy);
        if (alien) {
            alien->Update(alien_laser_texture);
        } else {
            enemy->Update();
        }
    }

    SpawnEnemies(window);
    WorldCollision(window);
}
```


## 4. Encapsulation

**Requirement:**  
- Use proper encapsulation by keeping class members private/protected and providing public getters/setters.

**Implementation:**  
- Each class hides its internal data. For example, `Entity`’s position is private with public access methods.

**Example:**  
```cpp
class Entity
{
    protected:
        sf::Sprite m_sprite;
        sf::Texture m_texture;

        // ....
    
    public:
        //Getters
        const sf::Vector2f& GetPosition() const;
        const sf::FloatRect GetBounds() const;
    
        //Setters
        void SetPosition(const float x, const float y);
        void SetTexture(sf::Texture* texture);
        void SetSize(float size);

        // ...

};
