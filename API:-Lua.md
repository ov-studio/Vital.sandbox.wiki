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

## ━ Methods

### ━ vm::isNil()
##### @Objective: Verifies whether the specified index of stack contains a `nil` value.
```c++
bool result = vm -> isNil(int index);
```

---

### ━ vm::isBool()
##### @Objective: Verifies whether the specified index of stack contains a `boolean` value.
```c++
bool result = vm -> isBool(int index);
```

---

### ━ vm::isString()
##### @Objective: Verifies whether the specified index of stack contains a `string` value.
```c++
bool result = vm -> isString(int index);
```

---

### ━ vm::isNumber()
##### @Objective: Verifies whether the specified index of stack contains a `number` value.
```c++
bool result = vm -> isNumber(int index);
```

---

### ━ vm::isTable()
##### @Objective: Verifies whether the specified index of stack contains a `table` value.
```c++
bool result = vm -> isTable(int index);
```

---

### ━ vm::isThread()
##### @Objective: Verifies whether the specified index of stack contains a `thread` value.
```c++
bool result = vm -> isThread(int index);
```

---

### ━ vm::isUserData()
##### @Objective: Verifies whether the specified index of stack contains a `userdata` value.
```c++
bool result = vm -> isUserData(int index);
```

---

### ━ vm::isFunction()
##### @Objective: Verifies whether the specified index of stack contains a `function` value.
```c++
bool result = vm -> isFunction(int index);
```