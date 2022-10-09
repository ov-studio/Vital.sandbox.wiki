## ━ What's the Objective?

Advanced audio simulation utilizing the power, limits & capabilities of industry standard audio engine: [**FMOD**](https://www.fmod.com).

Bring your sandbox to life by utilizing our straightforward higher level scripting APIs provided by audio module.

Want to build a game/server focusing heavily on music? footpath sound for your character? material sounds? or just an awesome environment ambience? Don't hold your breathe, FMOD best suits all your audio needs. 

## ━ APIs

### ━ sound.create() (Shared)
##### @Objective: Creates a sound entity.
```lua
local userdata: sound* = sound.create(
  string: path
)
```

---

### ━ sound.destroy() (Shared)
##### @Objective: Destroys an existing sound entity.
```lua
local bool: result = sound.destroy(
  userdata: sound*
)
```

---

### ━ sound.play() (Shared)
##### @Objective: Plays an existing sound entity.
```lua
local bool: result = sound.play(
  userdata: sound*
)
```

---

### ━ sound.play() (Shared)
##### @Objective: Stops an existing sound entity.
```lua
local bool: result = sound.stop(
  userdata: sound*
)
```

## ━ API Categories

- [**Checker**](https://github.com/ov-studio/Vital.sandbox/wiki/Sandbox:-Lua:-Sound:-Checker)
- [**Setter**](https://github.com/ov-studio/Vital.sandbox/wiki/Sandbox:-Lua:-Sound:-Setter)
- [**Getter**](https://github.com/ov-studio/Vital.sandbox/wiki/Sandbox:-Lua:-Sound:-Getter)
