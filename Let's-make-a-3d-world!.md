Actually, it's hard to make something very cool for now, but let's make a simple 3D world.
First, we need to create Camera which will render objects in world.
```java
Camera cam = new Camera(new Position(0, 0, -50);
```
This will create a camera at position `x: 0`, `y:0`, `z: -50`
So, let's make list of vertices for our object:
```java
ArrayList<Vertex> obj1 = new ArrayList<Vertex> {{
   add(new Vertex(new Position(10, 20, 100));
   add(new Vertex(new Position(20, 30, 120));
}};
```
> Warning! For now you can't create object with more than 2 vertices! (I can't fix it.) But you can make more than 1 Object 