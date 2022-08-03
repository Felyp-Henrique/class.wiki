The **class** is a simple library to do **OOP** in Lua. It's based in Python and Java. It's all features about this library:

* Superclass **object**, everything inherit from **object**.
* The **class** method to define classes.
* The **super** function to call ancestor method on superclass.

## class

The **class** method is used to define classes. Pass as arguments the definition about your class.

### class(definition: table) -> class

Let's see the options of _definition_:

|Option     |Description                    |
|:----------|:------------------------------|
|extends    |List of classes to extends.    |
|new        |The constructor method.        |

Let's see the example:

```lua
Point = class {
    new = function (self, x, y)
        self.x = x or 0
        self.y = y or 0
    end
}
```

## super

### super(self: object, superclass: class) -> any

## object

The **object** is the main super class. All classes inherit from **object**. The **object** class provided the minimal methods to work about objects.

### object.to_string(self: object) -> string

It returns string format of object.

```lua
> obj:to_string()
"table: any_number_here"
```

### object.clone(self: object) -> object

It returns a clone object about itself.

```lua
> local obj = object:new { x = 200 }
> obj.x
200
> local clone = obj:clone()
> clone.x
200
```

### object.equals(self: object, other: object) -> boolean

It returns `true` if other object is equals itself.

```lua
> obj1:equals(obj2)
true -- or false
```