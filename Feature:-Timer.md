## ━ What's the Objective?

Timer are useful when you've to repeat specific handler at some specified interval for `n` times. MTA's built in Timers are trash for direct usage especially if you've to pass arguments such as tables since by default `Arguments` aren't passed by reference. 

## ━ APIs

### ━ timer:getType() (Shared)
##### @Objective: Retrieve's instance's type.
```lua
local string: type = self:getType()
```

---

### ━ timer:create() (Shared)
##### @Objective: Creates a new timer.
```lua
local timer: cTimer = timer:create(
  function: exec,
  int: interval,
  int: executions,
  ~: ...arguments
)
```

---

### ━ timer:destroy() (Shared)
##### @Objective: Destroys an existing timer.
```lua
local bool: result = self:destroy()
```