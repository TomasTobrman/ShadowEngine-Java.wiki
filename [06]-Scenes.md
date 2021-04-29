# Getting Started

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