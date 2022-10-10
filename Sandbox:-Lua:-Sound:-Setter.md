## ━ APIs

### ━ sound.setPriority()
##### @Objective: Sets sound's priority.
```lua
local bool: result = sound.setPriority(
  userdata: sound*,
  int: value
)
```

---

### ━ sound.setPaused()
##### @Objective: Sets sound's pause state.
```lua
local bool: result = sound.setPaused(
  userdata: sound*,
  bool: result
)
```

---

### ━ sound.setLooped()
##### @Objective: Sets sound's loop state.
```lua
local bool: result = sound.setLooped(
  userdata: sound*,
  bool: result
)
```

---

### ━ sound.setLoopCount()
##### @Objective: Sets sound's loop count.
```lua
local bool: result = sound.setLoopCount(
  userdata: sound*,
  int: value
)
```

---

### ━ sound.setLoopPoint()
##### @Objective: Sets sound's loop point.
```lua
local bool: result = sound.setLoopPoint(
  userdata: sound*,
  int: startTick,
  int: endTick
)
```

---

### ━ sound.setPitch()
##### @Objective: Sets sound's pitch.
```lua
local bool: result = sound.setPitch(
  userdata: sound*,
  float: value
)
```

---

### ━ sound.setFrequency()
##### @Objective: Sets sound's frequency.
```lua
local bool: result = sound.setFrequency(
  userdata: sound*,
  float: value
)
```

---

### ━ sound.setVolume()
##### @Objective: Sets sound's volume.
```lua
local bool: result = sound.setVolume(
  userdata: sound*,
  float: value
)
```

---

### ━ sound.setVolumeRamped()
##### @Objective: Sets sound's volume's ramp state.
```lua
local bool: result = sound.setVolumeRamped(
  userdata: sound*,
  bool: result
)
```

---

### ━ sound.setMuted()
##### @Objective: Sets sound's mute state.
```lua
local bool: result = sound.setMuted(
  userdata: sound*,
  bool: result
)
```

---

### ━ sound.setPosition()
##### @Objective: Sets sound's playback position.
```lua
local bool: result = sound.setPosition(
  userdata: sound*,
  int: positionTick
)
```

---

### ━ sound.setPan()
##### @Objective: Sets sound's pan.
```lua
local bool: result = sound.setPan(
  userdata: sound*,
  float: value
)
```

---

### ━ sound.setMixInputLevels()
##### @Objective: Sets sound's mix input levels.
```lua
local bool: result = sound.setMixInputLevels(
  userdata: sound*,
  table: level
)

--Note: level table must be an array of any size consisting float values
level: {0, 0, 0, 0, ...}
```

---

### ━ sound.setMixOutputLevels()
##### @Objective: Sets sound's mix output levels.
```lua
local bool: result = sound.setMixOutputLevels(
  userdata: sound*,
  table: level
)

--Note: level table must be strictly in the format as indicated below:
level: {
  float: frontLeft = 0,
  float: frontRight = 0,
  float: center = 0,
  float: lowFrequency = 0,
  float: surroundLeft = 0,
  float: surroundRight = 0,
  float: backLeft = 0,
  float: backRight = 0
}
```

---

### ━ sound.setMixMatrix()
##### @Objective: Sets sound's mix matrix.
```lua
local bool: result = sound.setMixMatrix(
  userdata: sound*,
  table: matrix
)

--Note: matrix table must be a 2D array of any size consisting float values
matrix: {
  {0, 0, 0, 0, ...},
  {0, 0, 0, 0, ...},
  {0, 0, 0, 0, ...},
  ...
}
```

---

### ━ sound.set3D()
##### @Objective: Sets sound's 3D state.
```lua
local bool: result = sound.set3D(
  userdata: sound*,
  bool: result
)
```

---

### ━ sound.set3DAttributes()
##### @Objective: Sets sound's 3D attributes.
```lua
local bool: result = sound.set3DAttributes(
  userdata: sound*,
  table: position,
  table: velocity
)

--Note: position table must be strictly in the format as indicated below:
position: {
  float: x = 0,
  float: y = 0,
  float: z = 0
}

--Note: velocity table must be strictly in the format as indicated below:
velocity: {
  float: x = 0,
  float: y = 0,
  float: z = 0
}
```

---

### ━ sound.set3DConeSettings()
##### @Objective: Sets sound's 3D cone settings.
```lua
local bool: result = sound.set3DConeSettings(
  userdata: sound*,
  table: setting
)

--Note: setting table must be strictly in the format as indicated below:
setting: {
  float: insideAngle = 0,
  float: outsideAngle = 0,
  float: outsideVolume = 0
}
```

---

### ━ sound.set3DConeOrientation()
##### @Objective: Sets sound's 3D cone orientation.
```lua
local bool: result = sound.set3DConeOrientation(
  userdata: sound*,
  table: orientation
)

--Note: orientation table must be strictly in the format as indicated below:
orientation: {
  float: x = 0,
  float: y = 0,
  float: z = 0
}
```

---

### ━ sound.set3DDistanceFilter()
##### @Objective: Sets sound's 3D distance filter.
```lua
local bool: result = sound.set3DDistanceFilter(
  userdata: sound*,
  bool: isEnabled,
  table: filter
)

--Note: filter table must be strictly in the format as indicated below:
filter: {
  float: customLevel = 0,
  float: centerFrequency = 0
}
```

---

### ━ sound.set3DDopplerLevel()
##### @Objective: Sets sound's 3D doppler level.
```lua
local bool: result = sound.set3DDopplerLevel(
  userdata: sound*,
  float: value
)
```

---

### ━ sound.set3DLevel()
##### @Objective: Sets sound's 3D level.
```lua
local bool: result = sound.set3DLevel(
  userdata: sound*,
  float: value
)
```

---

### ━ sound.set3DRange()
##### @Objective: Sets sound's 3D range.
```lua
local bool: result = sound.set3DRange(
  userdata: sound*,
  float: minDistance,
  float: maxDistance
)
```

---

### ━ sound.set3DOcclusion()
##### @Objective: Sets sound's 3D occlusion.
```lua
local bool: result = sound.set3DOcclusion(
  userdata: sound*,
  table: occlusion
)

--Note: occlusion table must be strictly in the format as indicated below:
occlusion: {
  float: directOcclusion = 0,
  float: reverbOcclusion = 0
}
```

---

### ━ sound.set3DSpread()
##### @Objective: Sets sound's 3D spread.
```lua
local bool: result = sound.set3DSpread(
  userdata: sound*,
  float: value
)
```