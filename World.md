# Area
## Info
Area class is used to define the area of specific size, location and shape and check the player presence in it. With proper event listeners it allows to create truly interactive world.

## Usage
Area objects are defined using the constructor which defies area center, size in three dimensions and shape.

Creating `6`x`8`x`10` area with shape of cuboid:

```java
Area area = new Area(location, 3, 4, 5, AreaShape.CUBOID);
```

As Area constructor overload accepts the supplier of location, the area center can be dependant from e.g. player's location.

Creating a sphere area with radius equal 10 and center in player's location:

```java
Area personalArea = new Area(player::getLocation, 10, 10, 10, AreaShape.ELLIPSOID);
```

# AreaController
## Info
AreaController is the controller used to operate on Area objects and predicate if certain location, thus also certain entity, is within the bounds of any area. Controller will pick the area of the highest priority.

## Usage
AreaController object is created using constructor accepting the plugin object.

```java
AreaController controller = new AreaController(this);
controller.addArea(area, 1);
```

> **Note:** It may also accept the predefined `<Area, Integer>` priority map.