## ━ Checkers

### ━ vm::isNil()
##### @Objective: Verifies whether vm's specified stack index contains a `nil` value.
```c++
bool result = vm -> isNil(int index);
```

---

### ━ vm::isBool()
##### @Objective: Verifies whether vm's specified stack index contains a `boolean` value.
```c++
bool result = vm -> isBool(int index);
```

---

### ━ vm::isString()
##### @Objective: Verifies whether vm's specified stack index contains a `string` value.
```c++
bool result = vm -> isString(int index);
```

---

### ━ vm::isNumber()
##### @Objective: Verifies whether vm's specified stack index contains a `number` value.
```c++
bool result = vm -> isNumber(int index);
```

---

### ━ vm::isTable()
##### @Objective: Verifies whether vm's specified stack index contains a `table` value.
```c++
bool result = vm -> isTable(int index);
```

---

### ━ vm::isThread()
##### @Objective: Verifies whether vm's specified stack index contains a `thread` value.
```c++
bool result = vm -> isThread(int index);
```

---

### ━ vm::isUserData()
##### @Objective: Verifies whether vm's specified stack index contains a `userdata` value.
```c++
bool result = vm -> isUserData(int index);
```

---

### ━ vm::isFunction()
##### @Objective: Verifies whether vm's specified stack index contains a `function` value.
```c++
bool result = vm -> isFunction(int index);
```