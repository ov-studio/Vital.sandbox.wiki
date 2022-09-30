## ━ What's the Objective?

Vital exposes custom crypto module to suit various sandboxing strategies since Lua provides none natively.

## ━ Algorithm Modes
```
AES128  ━│  Key-Length: 16
AES192  ━│  Key-Length: 24
AES256  ━│  Key-Length: 32
```

## ━ APIs

### ━ crypto:sha1() (Shared)
##### @Objective: Retrieves SHA1 hash of provided buffer.
```lua
local string: result = crypto:sha1(
  string: buffer
)
```

---

### ━ crypto:sha224() (Shared)
##### @Objective: Retrieves SHA224 hash of provided buffer.
```lua
local string: result = crypto:sha224(
  string: buffer
)
```

---

### ━ crypto:sha256() (Shared)
##### @Objective: Retrieves SHA256 hash of provided buffer.
```lua
local string: result = crypto:sha256(
  string: buffer
)
```

---

### ━ crypto:sha384() (Shared)
##### @Objective: Retrieves SHA384 hash of provided buffer.
```lua
local string: result = crypto:sha384(
  string: buffer
)
```

---

### ━ crypto:sha512() (Shared)
##### @Objective: Retrieves SHA512 hash of provided buffer.
```lua
local string: result = crypto:sha512(
  string: buffer
)
```

---

### ━ crypto:encrypt() (Shared)
##### @Objective: Encrypts buffer using specified alogrithm.
```lua
local string: result, string: iv = crypto:encrypt(
  string: mode, --Algorithm mode to use; Refer the attached list above ^
  string: buffer,
  string: key
)
```

---

### ━ crypto:decrypt() (Shared)
##### @Objective: Decrypts buffer using specified alogrithm.
```lua
local string: result, string: iv = crypto:decrypt(
  string: mode, --Algorithm mode to use; Refer the attached list above ^
  string: buffer,
  string: key,
  string: iv --Exact IV given by 'crypto:encrypt()' must be provided. 
)
```