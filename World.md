# Area
## Info
Area class is used to define the area of specific size, location and shape and check the player presence in it. With proper event listeners it allows to create truly interactive world.

## Usage
Area objects are defined using the constructor which defies area center, size in three dimensions and shape.

Creating 6x8x10 area with shape of rectangle:
```java
Area area = new Area(location, 3, 4, 5, AreaShape.RECTANGLE);
```