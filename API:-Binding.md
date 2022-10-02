## ━ APIs

### ━ Vital::Lua::API::onErrorHandle()
##### @Objective: Attaches a error handler.
```c++
bool result = Vital::Lua::API::onErrorHandle(std::function<void(std::string&)> exec);
```

---

### ━ Vital::Lua::API::error()
##### @Objective: Throws a error explicitly without any callstack details.
```c++
bool result = Vital::Lua::API::error(std::string& error);
```

---

### ━ Vital::Lua::API::bind()
##### @Objective: Binds a C++ function to the Lua vm.
```c++
bool result = Vital::Lua::API::bind(std::string parent, std::string name, vital_exec exec);
```

---

### ━ Vital::Lua::API::unbind()
##### @Objective: Unbinds bound C++ function from the Lua vm.
```c++
bool result = Vital::Lua::API::unbind(std::string parent, std::string name, vital_exec exec);
```

---

### ━ Vital::Lua::API::boot()
##### @Objective: Boots all custom implemented library bindings.
```c++
bool result = Vital::Lua::API::boot();
```