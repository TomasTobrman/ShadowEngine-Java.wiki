# Get the Engine
Download a version of ShadowEngine from the [releases page](https://github.com/TireaDev/ShadowEngine-Java/releases).

Import it as a library/dependency to your project.

# Creating a project

Create an Application class that imports and extends ShadowEngine. You can have only one class that extends the main ShadowEngine class.
```java
import com.tireadev.shadowengine.ShadowEngine;

public class Application extends ShadowEngine {
// ...
```

You have to implement and override some methods. These are called automatically by the engine:
```java
@Override
public void onAwake() {}
// called at the end of construct()
// usually used to load resources from the disk

@Override
public void onStart() {}
// called on start()
// usually used to instantiate your game states

@Override
public void onUpdate(float deltaTime) {}
// called every frame
// used for logic and rendering

@Override
public void onClose() {}
// called on Application close or close()
// usually used for cleanup and or saving
```

You can also add your own methods, but custom ones will not be called automatically by the engine.

You have to also make your own main method. The easiest is to put it into your Application class, but you can put it anywhere.
```java
public static void main(String[] args) {
  Application app = new Application();
  if (app.construct(int width, int height, String title, boolean vsync, boolean hideCursor)) {
    app.start();
  }
}
```
`app.construct` creates the application and the window with width, height and title you provide.

You can choose if you want to turn vsync on, and if mouse cursor should be hidden.

`app.start` starts the application loop and opens the window.

If you want to run your application on MACOS, you have to add `-XstartOnFirstThread` as a JVM option.