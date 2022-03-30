First we will look the piece of code and then we will learn how it's works: 

```lua
class = required('class').class
super = required('class').super

Point = class('Point', {
    statics = {
        DEFAULT_X = 0,
        DEFAULT_Y = 0
    },
    constructor = function(self, x, y)
        self.x = x
        self.y = y
    end,
    getDistance = function(self, point)
        return math.sqrt((point.x - self.x) ^ 2 + (point.y - self.y) ^ 2)
    end
})

Player = class('Player', {
    extends = {Point},
    constructor = function(self, x, y, nickname, life)
        super(self).constructor(x, y)
        self.nickname = nickname
        self.life = life
    end
})
```

There are many things happening here. First we are importing the function **class** and function **super** from file **class.lua**:

```lua
class = required('class').class
super = required('class').super
```

Here, we define the class **Point** and will be use to defined one point in screen. The function **class** have two arguments, **signature** and **definition**. The first is used to define the name of type, the library use this signature to check types. The definition, we use to configure the class.

The class **Point** have two **statics** members defined, the **DEFAULT_X** and **DEFAULT_Y**. We defined one constructor, similar the **Python**, we pass two positional arguments **x** and **y**.

In next step, our class have one method, and we can use this method in instance of class. The method **getDistance** can be use to calculate the distance between two points, one point is the itself instance and other point is passed in the positional argument.

```lua
Point = class('Point', {
    statics = {
        DEFAULT_X = 0,
        DEFAULT_Y = 0
    },
    constructor = function(self, x, y)
        self.x = x
        self.y = y
    end,
    getDistance = function(self, point)
        return math.sqrt((point.x - self.x) ^ 2 + (point.y - self.y) ^ 2)
    end
})
```

Later, we define other class, **Player**. This class **inherit** the class **Point**:

```lua
Player = class('Player', {
    extends = {Point}, -- here the inheritance
```
In constructor we defined with four arguments, **x**, **y**, **nickname** and **life**. In the scope of constructor we use the function **super** to call the constructor of **Point** that we inherited in our class **Player**. **Remind you, the static members is inherited too.**

```lua
...
    constructor = function(self, x, y, nickname, life)
        super(self).constructor(x, y) -- here we call the constructor of Point class
        self.nickname = nickname
        self.life = life
    end
...
```

The method **getDistance** can be used in **Player** too.

Now, we can create the **Enemy** class:

```lua
Enemy = class('Enemy', {
    extends = {Point},
    constructor = function(self, x, y, life, force)
        super(self).constructor(x, y)
        self.life = life
        self.force = force
    end
})
```

Now, we instantiate both class and we use the method **getDistance**:

```lua
-- run the complete code and look the result :D

local hero = Player:new(Player.DEFAULT_X, Player.DEFAULT_Y, 'Max', 100)
local monster = Enemy:new(400, 350, 'Monster', 180)

print(hero:getDistance(monster))
print(monster:getDistance(hero))
```