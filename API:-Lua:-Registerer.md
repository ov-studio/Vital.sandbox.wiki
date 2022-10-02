## ━ Methods

### ━ vm::registerBool()
##### @Objective: Pushes provided `bool` value to the `table` (located at topmost index of the stack).
> ##### ℹ️ index[(#index + 1)] = value
```c++
void result = vm -> registerBool(bool value);
```

---

### ━ vm::registerString()
##### @Objective: Pushes provided `string` value to the `table` (located at topmost index of the stack).
> ##### ℹ️ index[(#index + 1)] = value
```c++
void result = vm -> registerString(std::string& value);
```

---

### ━ vm::registerInt()
##### @Objective: Pushes provided `number` (integer) value to the `table` (located at topmost index of the stack).
> ##### ℹ️ index[(#index + 1)] = value
```c++
void result = vm -> registerInt(int value);
```

---

### ━ vm::registerFloat()
##### @Objective: Pushes provided `number` (float) value to the `table` (located at topmost index of the stack).
> ##### ℹ️ index[(#index + 1)] = value
```c++
void result = vm -> registerFloat(float value);
```

---

### ━ vm::registerDouble()
##### @Objective: Pushes provided `number` (double) value to the `table` (located at topmost index of the stack).
> ##### ℹ️ index[(#index + 1)] = value
```c++
void result = vm -> registerDouble(double value);
```

---

### ━ vm::registerFunction()
##### @Objective: Pushes provided `function` to the `table` (located at topmost index of the stack).
> ##### ℹ️ index[(#index + 1)] = exec
```c++
void result = vm -> registerFunction(vital_exec& exec);
```
