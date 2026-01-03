## ━ APIs

### ━ Vital::Sandbox::JS::create()
##### @Objective: Creates a new VM.
```c++
vital_vm* vm = new Vital::Sandbox::JS::create();
```

---

### ━ Vital::Sandbox::JS::fetchVM()
##### @Objective: Retrieves vm by its state's reference.
```c++
vital_vm* vm = Vital::Sandbox::JS::fetchVM(vital_ref* vm);
```

---

### ━ Vital::Sandbox::JS::toVM()
##### @Objective: Retrieves valid VM equivalent.
```c++
vital_vm* vm = Vital::Sandbox::JS::fetchVM(void* vm);
```

## ━ Methods

- [**Checker**](https://github.com/ov-studio/Vital.sandbox/wiki/API:-JS:-VM:-Checker)
- [**Setter**](https://github.com/ov-studio/Vital.sandbox/wiki/API:-JS:-VM:-Setter)
- [**Getter**](https://github.com/ov-studio/Vital.sandbox/wiki/API:-JS:-VM:-Getter)
- [**Pusher**](https://github.com/ov-studio/Vital.sandbox/wiki/API:-JS:-VM:-Pusher)

### ━ vm::destroy()
##### @Objective: Destroys targetted vm.
```c++
bool result = vm -> destroy();
```

---

### ━ vm::pop()
##### @Objective: Pops specified number of values from top of the stack.
```c++
void result = vm -> pop(int count = 1);
```

---

### ━ vm::execute()
##### @Objective: Executes a C++ function safely on the vm while reporting encountered exceptions.
> ##### ⚠️ To be used only within bound C++ functions.
```c++
int result = vm -> execute(std::function<int()> exec);
```

---

### ━ vm::loadString()
##### @Objective: Runs specified buffer on the vm.
```c++
bool result = vm -> loadString(std::string& buffer);
```

---

### ━ vm::throwError()
##### @Objective: Throws a error with call stack details.
```c++
bool result = vm -> throwError(std::string& error = "");
```