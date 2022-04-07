# class(signature: string, definition: table | nil) -> table

**Parameters**

**Example**

# gclass(signature: string, definition: table | nil) -> table

**Parameters**

**Example**

# super(object: table) -> table

**Parameters**

**Example**

```lua
Player = class('Player', {
    extends = {Point},
    constructor = function(self, x, y, nickname)
        super(self).constructor(x, y)
        self.nickname = nickname
    end
})
```

# Object()

## Object.getType() -> string

**Parameters**

**Example**

```lua
local typeName = Object.getType()

print(typeName)
```

## Object.getBases() -> table

**Parameters**

**Example**

```lua
local inheritedClassesList = Object.getBases()

for _, class in ipairs(inheritedClassesList) do
    print(class.getType())
end
```

## Object.close(self) -> Object

**Parameters**

**Example**

```lua
local object = Object()

object.message = "hello world"

local other = object:clone()

print("object: " .. object.message)
print("other: " .. other.message)
```

## Object.equals(self, other: Object) -> boolean

**Parameters**

**Example**

```lua
if objectOne:equals(objectTwo) then
    print("they're equals!")
else
    print("they're not equals!")
end
```

## Object.toString(self) -> string

**Parameters**

**Example**

```lua
print(object:toString())
-- out is: <Object>
```
