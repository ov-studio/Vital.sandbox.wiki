## ━ Methods

### ━ vm::getArgCount()
##### @Objective: Retrieves argument count (number of elements inside the stack)
```c++
int result = vm -> getArgCount();
```

---

### ━ vm::getGlobal()
##### @Objective: Pushes value of global object's specified index at the top of the stack.
> ##### ℹ️ _G[index]
```c++
void result = vm -> getGlobal(std::string index);
```

---

### ━ vm::getBool()
##### @Objective: Retrieves `bool` value from stack's specified index.
```c++
bool result = vm -> getBool(int index);
```

---

### ━ vm::getString()
##### @Objective: Retrieves `string` value from stack's specified index.
```c++
std::string result = vm -> getString(int index);
```

---

### ━ vm::getInt()
##### @Objective: Retrieves `number` (integer) value from stack's specified index.
```c++
int result = vm -> getInt(int index);
```

---

### ━ vm::getFloat()
##### @Objective: Retrieves `number` (float) value from stack's specified index.
```c++
float result = vm -> getFloat(int index);
```

---

### ━ vm::getDouble()
##### @Objective: Retrieves `number` (double) value from stack's specified index.
```c++
double result = vm -> getDouble(int index);
```

---

### ━ vm::getTable()
##### @Objective: Pops topmost value as index, retrieves its value from `table` located at specified index and pushes it at the top of the stack.
> ##### ℹ️ index[(topmost value, i.e value at stack index -1)]
```c++
void result = vm -> getTable(int index);
```

---

### ━ vm::getTableField()
##### @Objective: Retrieves value from `table` located at specified index with provided index value and pushes it at the top of the stack.
> ##### ℹ️ index[value]
```c++
void result = vm -> getTableField(int value, int index = 1);
```
```c++
void result = vm -> getTableField(std::string value, int index = 1);
```

---

### ━ vm::createMetaTable()
##### @Objective: Pushes a new empty `metatable` at the top of the stack.
```c++
void result = vm -> createMetaTable(std::string value);
```

---

### ━ vm::setMetaTable()
##### @Objective: Pops the topmost value(`table`) and assigns it as new `metatable` to the value located at specified index.
> ##### ℹ️ index.metatable = (topmost value, i.e value at stack index -1)
```c++
void result = vm -> setMetaTable(int index);
```
```c++
void result = vm -> setMetaTable(std::string index);
```

---

### ━ vm::createUserData()
##### @Objective: Pushes a new `userdata` at the top of the stack and points it to specified pointer.
```c++
void result = vm -> createUserData(void* value);
```

---

### ━ vm::setUserData()
##### @Objective: Pushes provided `userdata` at the top of the stack.
```c++
void result = vm -> setUserData(void* value);
```

---

### ━ vm::setFunction()
##### @Objective: Pushes provided `function` at the top of the stack.
```c++
void result = vm -> setFunction(vital_exec& value);
```