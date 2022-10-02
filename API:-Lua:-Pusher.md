## ━ Methods

### ━ vm::pushBool()
##### @Objective: Pushes provided `bool` value to the `table` (located at topmost index of the stack).
> ##### ℹ️ index[(#index + 1)] = value
```c++
void result = vm -> pushBool(bool value);
```

---

### ━ vm::pushString()
##### @Objective: Pushes provided `string` value to the `table` (located at topmost index of the stack).
> ##### ℹ️ index[(#index + 1)] = value
```c++
void result = vm -> pushString(std::string& value);
```

---

### ━ vm::pushNumber()
##### @Objective: Pushes provided `number` (integer) value to the `table` (located at topmost index of the stack).
> ##### ℹ️ index[(#index + 1)] = value
```c++
void result = vm -> pushNumber(int value);
```

---

### ━ vm::pushFloat()
##### @Objective: Pushes provided `number` (float) value to the `table` (located at topmost index of the stack).
> ##### ℹ️ index[(#index + 1)] = value
```c++
void result = vm -> pushFloat(float value);
```

---

### ━ vm::pushDouble()
##### @Objective: Pushes provided `number` (double) value to the `table` (located at topmost index of the stack).
> ##### ℹ️ index[(#index + 1)] = value
```c++
void result = vm -> pushDouble(double value);
```

---

### ━ vm::pushFunction()
##### @Objective: Pushes provided `function` to the `table` (located at topmost index of the stack).
> ##### ℹ️ index[(#index + 1)] = exec
```c++
void result = vm -> pushFunction(vital_exec& exec);
```
