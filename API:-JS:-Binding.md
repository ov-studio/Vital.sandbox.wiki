## ━ APIs

### ━ Vital::JS::API::onErrorHandle()
##### @Objective: Attaches an error handler.
```c++
bool result = Vital::JS::API::onErrorHandle(std::function<void(std::string&)> exec);
```

---

### ━ Vital::JS::API::error()
##### @Objective: Throws a error explicitly without any callstack details.
```c++
bool result = Vital::JS::API::error(std::string& error);
```

---

### ━ Vital::JS::API::bind()
##### @Objective: Binds a C++ function to JS vms.
```c++
bool result = Vital::JS::API::bind(std::string parent, std::string name, vital_exec exec);
```

---

### ━ Vital::JS::API::unbind()
##### @Objective: Unbinds bound C++ function from JS vms.
```c++
bool result = Vital::JS::API::unbind(std::string parent, std::string name, vital_exec exec);
```

---

### ━ Vital::JS::API::boot()
##### @Objective: Boots all custom implemented library bindings.
```c++
bool result = Vital::JS::API::boot();
```