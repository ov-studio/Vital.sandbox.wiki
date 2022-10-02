## ━ What's the Objective?

Vital increases your productivity by providing straightforward optimized custom Lua bindings for C++ interface.

Looking to embed `lua` in your game project? game engine? sandbox (multiple lua resources?)? Don't worry, we've crafted it to suite the requirements of various projects.

Our abstraction layer supports creation/management of multiple vm's, custom error handling, dynamic interface bindings; Just embed and get started!

## ━ APIs

### ━ Vital::Lua::create()
##### @Objective: Creates a new VM.
```c++
vital_vm* vm = new Vital::Lua::create();
```

---

### ━ Vital::Lua::fetchVM()
##### @Objective: Retrieves vm by its state's reference.
```c++
vital_vm* vm = Vital::Lua::fetchVM(vital_ref* vm);
```

## ━ Methods

- [**Checker**](https://github.com/ov-studio/Vital.sandbox/wiki/API:-Lua:-Checker)
- [**Setter**](https://github.com/ov-studio/Vital.sandbox/wiki/API:-Lua:-Setter)
- [**Getter**](https://github.com/ov-studio/Vital.sandbox/wiki/API:-Lua:-Getter)
- [**Pusher**](https://github.com/ov-studio/Vital.sandbox/wiki/API:-Lua:-Pusher)

### ━ vm::destroy()
##### @Objective: Destroys targetted vm.
```c++
bool result = vm -> destroy();
```

---

### ━ vm::pop()
##### @Objective: Pops specified number of values from top of the stack.
```c++
bool result = vm -> pop(int count = 1);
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
bool result = vm -> throwError(std::string& error);
```