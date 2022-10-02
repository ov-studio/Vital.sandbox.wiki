## ━ Methods

### ━ vm::registerBool()
##### @Objective: Pushes provided `bool` value to the `table` (located at topmost index of the stack).
> ##### ℹ️ index[(#index + 1)] = value
```c++
void result = vm -> registerBool(std::string index, bool value);
```

---

### ━ vm::registerString()
##### @Objective: Pushes provided `string` value to the `table` (located at topmost index of the stack).
> ##### ℹ️ index[(#index + 1)] = value
```c++
void result = vm -> registerString(std::string index, std::string& value);
```

---

### ━ vm::registerInt()
##### @Objective: Pushes provided `number` (integer) value to the `table` (located at topmost index of the stack).
> ##### ℹ️ index[(#index + 1)] = value
```c++
void result = vm -> registerInt(std::string index, int value);
```

---

### ━ vm::registerFloat()
##### @Objective: Pushes provided `number` (float) value to the `table` (located at topmost index of the stack).
> ##### ℹ️ index[(#index + 1)] = value
```c++
void result = vm -> registerFloat(std::string index, float value);
```

---

### ━ vm::registerDouble()
##### @Objective: Pushes provided `number` (double) value to the `table` (located at topmost index of the stack).
> ##### ℹ️ index[(#index + 1)] = value
```c++
void result = vm -> registerDouble(std::string index, double value);
```

---

### ━ vm::registerFunction()
##### @Objective: Pushes provided `function` to the `table` (located at topmost index of the stack).
> ##### ℹ️ index[(#index + 1)] = exec
```c++
void result = vm -> registerFunction(std::string index, vital_exec& exec);
```
> ##### ℹ️ Appends instead to parent (global `table` matching the provided parent name) unlike the above.
```c++
void result = vm -> registerFunction(std::string index, vital_exec& exec, std::string parent);
```