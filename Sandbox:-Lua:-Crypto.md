## ━ What's the Objective?

Vital exposes custom crypto module to suit various sandboxing strategies since Lua provides none natively.

## ━ APIs

### ━ crypto:sha256() (Shared)
##### @Objective: Retrieves SHA256 hash of provided buffer.
```lua
local string: result = crypto:sha256(
  string: buffer
)
```