# What is ashley?
Ashley is an entity-component-system framework.
For more information look at [ashley-github-page](https://github.com/libgdx/ashley/wiki).
## Engine
Core element of ashley. Here you can add, delete entities and systems.


``` java
public class World{
   private Engine engine;
   public World(){
      engine = new Engine();
      // add new System to engine
      engine.addSystem(new XSystem());
      EntityX entityX= new EntityX();
      // adds new GameObject to engine
      engine.addEntity(entityX);
   } 

   public void update(float delta){
      //makes an iteration over all added systems and their entities they are handling
      engine.update(delta);
   }
}
```

## Entity
Entity is an object that has a couple of components.


``` java
public class EntityX extends Entity{
   public EntityX(){
      XComponent x = new XComponent();
      x.name = "hello World";
      addComponent(x);
   } 
}
```

## Component
Components are classes that consists only of fields/variables.

``` java
public class XComponent implements Component{
   public String name = "x";
}
```
## System
Systems are presenting the logic. Here you can set which system should handle which bunch of entities depending on their components.
``` java
public class SystemX extends IteratingSystem{

   protected ComponentMapper<XComponent> xMapper;

   public SystemX(){
      super(Family.all(XComponent.class).get());
      xMapper = ComponentMapper.getFor(XComponent.class);
   }

   public void processEntity(Entity entity, float deltaTime){
      System.out.println(xMapper.get(entity).name);
   }
```