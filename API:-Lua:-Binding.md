## ━ APIs

### ━ Vital::Sandbox::Lua::API::createErrorHandle()
##### @Objective: Attaches an error handler.
```c++
bool result = Vital::Sandbox::Lua::API::createErrorHandle(std::function<void(std::string&)> exec);
```

---

### ━ Vital::Sandbox::Lua::API::error()
##### @Objective: Throws a error explicitly without any callstack details.
```c++
bool result = Vital::Sandbox::Lua::API::error(std::string& error);
```

---

### ━ Vital::Sandbox::Lua::API::bind()
##### @Objective: Binds a C++ function to Lua vms.
```c++
bool result = Vital::Sandbox::Lua::API::bind(std::string parent, std::string name, vital_exec exec);
```

---

### ━ Vital::Sandbox::Lua::API::unbind()
##### @Objective: Unbinds bound C++ function from Lua vms.
```c++
bool result = Vital::Sandbox::Lua::API::unbind(std::string parent, std::string name, vital_exec exec);
```

---

### ━ Vital::Sandbox::Lua::API::boot()
##### @Objective: Boots all custom implemented library bindings.
```c++
bool result = Vital::Sandbox::Lua::API::boot();
```