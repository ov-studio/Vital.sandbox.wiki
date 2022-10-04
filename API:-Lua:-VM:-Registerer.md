## ━ Methods

### ━ vm::registerBool()
##### @Objective: Assigns provided `bool` value to the `object`'s (located at topmost index of the stack) specified index.
> ##### ℹ️ (topmost value, i.e value at stack index -1)[index] = value
```c++
void result = vm -> registerBool(std::string index, bool value);
```
```c++
void result = vm -> registerBool(std::string index, bool value, std::string parent);
```

---

### ━ vm::registerString()
##### @Objective: Assigns provided `string` value to the `object`'s (located at topmost index of the stack) specified index.
> ##### ℹ️ (topmost value, i.e value at stack index -1)[index] = value
```c++
void result = vm -> registerString(std::string index, std::string& value);
```
```c++
void result = vm -> registerString(std::string index, std::string& value, std::string parent);
```

---

### ━ vm::registerNumber()
##### @Objective: Assigns provided `number` value to the `object`'s (located at topmost index of the stack) specified index.
> ##### ℹ️ (topmost value, i.e value at stack index -1)[index] = value
```c++
void result = vm -> registerNumber(std::string index, int value);
```
```c++
void result = vm -> registerNumber(std::string index, int value, std::string parent);
```
```c++
void result = vm -> registerNumber(std::string index, float value);
```
```c++
void result = vm -> registerNumber(std::string index, float value, std::string parent);
```
```c++
void result = vm -> registerNumber(std::string index, double value);
```
```c++
void result = vm -> registerNumber(std::string index, double value, std::string parent);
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