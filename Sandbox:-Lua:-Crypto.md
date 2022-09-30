## ━ What's the Objective?

Vital exposes custom crypto module to suit various sandboxing strategies since Lua provides none natively.

## ━ Hash Modes
  - `SHA1`
  - `SHA224`
  - `SHA256`
  - `SHA384`
  - `SHA512`

## ━ Encryption Modes
  - `AES128` | Key-Length: 16
  - `AES192` | Key-Length: 24
  - `AES256` | Key-Length: 32

## ━ APIs

### ━ crypto:hash() (Shared)
##### @Objective: Hashes buffer using specified alogrithm.
```lua
local string: result = crypto:hash(
  string: mode, --Hash mode to use (Refer the attached list above)
  string: buffer
)
```

---

### ━ crypto:encrypt() (Shared)
##### @Objective: Encrypts buffer using specified alogrithm.
```lua
local string: result, string: iv = crypto:encrypt(
  string: mode, --Encryption mode to use (Refer the attached list above)
  string: buffer,
  string: key
)
```

---

### ━ crypto:decrypt() (Shared)
##### @Objective: Decrypts buffer using specified alogrithm.
```lua
local string: result, string: iv = crypto:decrypt(
  string: mode, --Encryption mode to use (Refer the attached list above)
  string: buffer,
  string: key,
  string: iv --Exact IV given by 'crypto:encrypt()' must be provided. 
)
```