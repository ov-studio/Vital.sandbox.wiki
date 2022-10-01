## ━ What's the Objective?

Vital exposes engine/application's specific APIs for sandboxing purposes.

## ━ APIs

### ━ engine.getSystemTick() (Shared)
##### @Objective: Retrieves system's tick.
```lua
local int: result = engine.getSystemTick()
```

---

### ━ engine.getApplicationTick() (Shared)
##### @Objective: Retrieves application's tick.
```lua
local int: result = engine.getApplicationTick()
```

---

### ━ engine.getClientTick() (Shared)
##### @Objective: Retrieves client's tick.
```lua
local int: result = engine.getClientTick()
```

---

### ━ engine.bindKey() (Shared)
##### @Objective: Binds specified handler to provided key.
```lua
local bool: state = engine.bindKey(
  string: key,
  function: exec
)
```

---

### ━ engine.unbindKey() (Shared)
##### @Objective: Unbinds specified handler from provided key.
```lua
local bool: state = engine.unbindKey(
  string: key,
  function: exec
)
```


---

### ━ engine.bindCommand() (Shared)
##### @Objective: Binds specified handler to provided command.
```lua
local bool: state = engine.bindCommand(
  string: command,
  function: exec
)
```

---

### ━ engine.unbindCommand() (Shared)
##### @Objective: Unbinds specified handler from provided command.
```lua
local bool: state = engine.unbindCommand(
  string: command,
  function: exec
)
```