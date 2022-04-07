Let's see a snippet of code and let's learn more how it's work:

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

Enemy = class('Enemy', {
    extends = {Point},
    constructor = function(self, x, y, life, force)
        super(self).constructor(x, y)
        self.life = life
        self.force = force
    end
})
```

Firstly, we defined the class **Point**. This have two **statics** members as **DEFAULT_X** and **DEFAULT_Y**. We defined the **constructor** too, with parameters **x** and **y**. This class have one method called **getDistance** and we can use only it when the class is instantiated.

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

Now, we defined the class **Player**, and it is inherit the class **Point**. 

```lua
Player = class('Player', {
    extends = {Point}, -- inherit the Point
```

The **constructor** have four arguments, **x**, **y**, **nickname** and **life**. In scope, we are calling the **constructor** of class **Point** through the function **super**.

```lua
...
    constructor = function(self, x, y, nickname, life)
        super(self).constructor(x, y) -- calling the constructor of Point
        self.nickname = nickname
        self.life = life
    end
...
```

Lastly, we defined the class **Enemy** that inherit the class **Point** too.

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

Let's run and see the result:

```lua
local hero = Player:new(Player.DEFAULT_X, Player.DEFAULT_Y, 'Max', 100)
local monster = Enemy:new(400, 350, 'Monster', 180)

print(hero:getDistance(monster))
print(monster:getDistance(hero))
```