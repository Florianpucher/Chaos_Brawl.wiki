# How to add game objects to the scene
## First Step: Create new entity class (Optional)
``` java
public class Archer extends Entity{
  public Archer(){
        // Tells the engine where the initial position of the object is
        TransformComponent transformComponent = new TransformComponent(); 
        transformComponent.setPosition(new Vector2(5,7.5f)); 
        // Which texture should be rendered on the position of this gameObject
        TextureComponent textureComponent = new TextureComponent();
        textureComponent.setTexture(AssetManager.getInstance().playerSkin);
        // If added the object will move to the position you set for movementComponent.targetPosition
        MovementComponent movementComponent = new MovementComponent(5,transformComponent);
        // Tells the engine that this component can attack
        CombatComponent combatComponent=new CombatComponent(10000.0,10,2,5,0,true);
        add(transformComponent);
        add(textureComponent);
        add(movementComponent);
        add(combatComponent);
        }
}

```
## Second Step: add this entity to the engine
Current class that includes the creation of new game objects is the World class in the package com.strategy_bit.chaos_brawl.world.
``` java
public class World{
  ...
  private MyEngine engine;
  ...
  /**
    * creates a new Archer depending and add it to the engine
    *
    *
    */
  public void createArcher(){
        Archer archer = new Archer();
        engine.addEntity(archer);
  }

}
```
