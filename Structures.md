
## 1. Stack and Heap Objects

**Requirement:**  
- Create situations where both stack and heap objects are used.

**Implementation:**  
- Entities like `Asteroids` and `Alien` are created on the heap by the `Enemy Manager`, while temporary objects like `enemy_data` are created on the stack.
```cpp
// filepath: include/managers/enemy_manager.h
void EnemyManager::SpawnAsteroids(sf::RenderWindow *window)
{
    this->m_spawn_timer+=0.5f;
    if(this->m_spawn_timer >= this->m_spawn_timer_max)
    {
        int type=RandomType();
        this->m_enemies.push_back(
            new Asteroid(
                type,
                m_textures[type-1],
                RandomLocation(window), -100.f
            ));
        this->m_spawn_timer=0.f;

        if(Const_Debug::enemy_debug)
            std::cout<<*m_enemies[m_enemies.size()-1];
    }
}
```

## 2. Use of Structs

**Requirement:**  
- Use structs together with classes.

**Implementation:**  
- Structs like `enemy_data` are used to store simple data for enemy types, while classes manage behavior.
```cpp
// filepath: include/entities/asteroids.h
struct enemy_data
{
    float movement_speed;
    int hp,hp_max;
    int damage, points;
    float size;
};
```
