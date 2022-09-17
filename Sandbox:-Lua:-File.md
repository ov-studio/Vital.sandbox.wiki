## ━ What's the Objective?

File module simulates file system as may have been observed in other languages (`Javascript` for example). Custom file manager module was essentially needed for sandbox implementation.

## ━ APIs
### ━ file:exists() (Shared)
##### @Objective: Verifies whether the specified file exists.
```lua
local bool: result = file:exists(
  string: path
)
```

---

### ━ file:delete() (Shared)
##### @Objective: Deletes the specified file.
```lua
local bool: result = file:delete(
  string: path
)
```

---

### ━ file:read() (Shared)
##### @Objective: Retrieves specified path's buffer data.
```lua
local string: result = file:read(
  string: path
)
```

---

### ━ file:write() (Shared)
##### @Objective: Writes buffer data to a specified path.
```lua
local bool: result = file:write(
  string: path,
  string: data
)
```

---

### ━ file:parseURL() (Shared)
##### @Objective: Parses url & returns all possible known datas.
```lua
local table: result = file:parseURL(
  string: path
)

result: {
    pointer = string: pointer, --rootDir (~/url) / localDir (@/url) / false
    url = string: url
    extension = string: extension, --Extension of file. (If detected any)
    file = string: file --Name of file. (If detected any)
    directory = string: directory  --Directory list the file is located within. (If detected any)
}
```

---

### ━ file:resolveURL() (Shared)
##### @Objective: Resolves & returns resolved url.
```lua
local string: result = file:resolveURL(
  string: path, --This can be relative path such as "@/dirA/dirB/dirC/.../.../dirD/file.json", "~/dirA/dirB/dirC/.../.../dirD/file.json", "dirB/dirC/.../.../dirD/file.json" etc
  string: chroot --(Optional) If specified resolver will be limited within specified chroot's scope
)
```