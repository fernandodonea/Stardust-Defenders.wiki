## 1. Overloading Constructors and Destructors

**Requirement:**  
- Provide multiple constructors and properly implement destructors to manage resources.

**Implementation:**  
- A class like `Bullet` has it's constructor overloaded to allow different spawning positions.

```cpp
//filepath: include/entities/bullet.h
class Bullet: public Projectile
{
    private:
        // ...
    public:
        //Constructor and destructor
        Bullet()=default;
        Bullet(sf::Texture* texture,float pos_x, float pos_y);
        virtual ~Bullet()=default;
};
```
- A class like `Projectile Manager` has its destructor overloaded implemented to clean up resources.

```cpp
//filepath: src/manager/projectile_manager.cpp
ProjectileManager::~ProjectileManager()
{
    // Delete any bullets left
    for(auto *i: this->m_lasers)
    {
        delete i;
    }
}
```

## 2. Operator Overloading

**Requirement:**  
- Overload operators such as "+" and "<<" when their use is natural.

**Implementation:**  
- Overloaded the `<<` operator to output information for for entities when debugging.

```cpp
//filepath: include/entities/entity.h
class Entity
{
    protected:
        //...
    
    public:
        //...

        virtual std::string ToString() const = 0;
        
        //operator << overload
        friend std::ostream& operator<<(std::ostream& os, const Entity& entity) {
        os << entity.ToString();
        return os;
        }
};
```
In each derived class from `Entity`, the `ToString` method is implemented to provide specific information about the entity.


## 3. Function Overloading
**Requirement:**
- Overload functions to provide different behaviors based on parameters.

**Implementation:**
- The `Entity` class has an overloaded methods like `SetPosition` and `Move` to accept either `float` values or `sf::Vector2f` objects.

```cpp

class Entity
{
    protected:
        //...
    
    public:

        void SetPosition(const float x, const float y);
        void SetPosition(const sf::Vector2f pos);

        //...
    
        void Move(const float dir_x, const float dir_y);
        void Move(const sf::Vector2f direction); 
        //...
};
```
