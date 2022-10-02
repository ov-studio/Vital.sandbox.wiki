## ━ Methods

### ━ vm::registerBool()
##### @Objective: Assigns provided `bool` value to the `object`'s (located at topmost index of the stack) specified index.
> ##### ℹ️ (topmost value, i.e value at stack index -1)[index] = value
```c++
void result = vm -> registerBool(std::string index, bool value);
```

---

### ━ vm::registerString()
##### @Objective: Assigns provided `string` value to the `object`'s (located at topmost index of the stack) specified index.
> ##### ℹ️ (topmost value, i.e value at stack index -1)[index] = value
```c++
void result = vm -> registerString(std::string index, std::string& value);
```

---

### ━ vm::registerInt()
##### @Objective: Assigns provided `number` (integer) value to the `object`'s (located at topmost index of the stack) specified index.
> ##### ℹ️ (topmost value, i.e value at stack index -1)[index] = value
```c++
void result = vm -> registerInt(std::string index, int value);
```

---

### ━ vm::registerFloat()
##### @Objective: Assigns provided `number` (float) value to the `object`'s (located at topmost index of the stack) specified index.
> ##### ℹ️ (topmost value, i.e value at stack index -1)[index] = value
```c++
void result = vm -> registerFloat(std::string index, float value);
```

---

### ━ vm::registerDouble()
##### @Objective: Assigns provided `number` (double) value to the `object`'s (located at topmost index of the stack) specified index.
> ##### ℹ️ (topmost value, i.e value at stack index -1)[index] = value
```c++
void result = vm -> registerDouble(std::string index, double value);
```

---

### ━ vm::registerFunction()
##### @Objective: Assigns provided `function` to the `object`'s (located at topmost index of the stack) specified index.
> ##### ℹ️ (topmost value, i.e value at stack index -1)[index] = exec
```c++
void result = vm -> registerFunction(std::string index, vital_exec& exec);
```
> ##### ℹ️ Unlike the above, it registers to the global parent (`object`). Useful for namespacing your functions.
```c++
void result = vm -> registerFunction(std::string index, vital_exec& exec, std::string parent);
```