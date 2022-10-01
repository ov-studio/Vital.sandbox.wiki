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