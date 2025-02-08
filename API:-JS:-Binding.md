## ━ APIs

### ━ Vital::Sandbox::JS::API::createErrorHandle()
##### @Objective: Attaches an error handler.
```c++
bool result = Vital::Sandbox::JS::API::createErrorHandle(std::function<void(std::string&)> exec);
```

---

### ━ Vital::Sandbox::JS::API::error()
##### @Objective: Throws a error explicitly without any callstack details.
```c++
bool result = Vital::Sandbox::JS::API::error(std::string& error);
```

---

### ━ Vital::Sandbox::JS::API::bind()
##### @Objective: Binds a C++ function to JS vms.
```c++
bool result = Vital::Sandbox::JS::API::bind(std::string parent, std::string name, vital_exec exec);
```

---

### ━ Vital::Sandbox::JS::API::unbind()
##### @Objective: Unbinds bound C++ function from JS vms.
```c++
bool result = Vital::Sandbox::JS::API::unbind(std::string parent, std::string name, vital_exec exec);
```

---

### ━ Vital::Sandbox::JS::API::boot()
##### @Objective: Boots all custom implemented library bindings.
```c++
bool result = Vital::Sandbox::JS::API::boot();
```