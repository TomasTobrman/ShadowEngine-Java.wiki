# Creating a Scene

Create new class with a descriptive name of your scene and extend the Scene class from the `com.tireadev.shadowengine` package. You can have how many classes extending the Scene class as you need.

```java
import com.tireadev.shadowengine.Scene;

public class MainScene extends Scene {
// ...
```

You have to implement and override some methods.

```java
public MainScene(ShadowEngine instance) {
  super(instance);
}

@Override
public void onUpdate(float deltaTime) {}
```

You can also override these other methods:
```java
@Override
public void onAwake() {}

@Override
public void onStart() {}

@Override
public void onClose() {}
```

None of these methods are called automatically, so you have to call them yourself when and where you see fit.

---

# Using a Scene

To use a scene, you have to create an object of that scene, and call all necessary methods.

You can mark a Scene as an "Active Scene" by calling `.setActive()` on the scene object.
```java
MainScene mainScene = new MainScene(instance);
mainScene.setActive();
```

The instance passed into the scene class is an instance of your main Application class extending the ShadowEngine class. You can call all of the engines' methods through this instance.
```java
@Override
public void onUpdate(float deltaTime) {

  instance.drawImage(32, 300, image, 4);
  // draws an image on the position [32;300] with the pixel scale of 4

  // ...
}
```

You can also use scenes inside of scenes, i.e. `UIScene`, `EffectsScene`, `MapScene`, etc. combined into a `GameScene`.

To use the Active Scene, call its methods through the `Scene.active` object.