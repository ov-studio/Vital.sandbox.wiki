## ━ Methods

### ━ vm::setGlobal()
##### @Objective: Pops the topmost value and assigns it to global object's specified index.
> ##### ℹ️ `_G[index] = value` [value - topmost value(i.e, value at index -1)].

```c++
void result = vm -> setGlobal(std::string index);
```

---

### ━ vm::setNil()
##### @Objective: Pushes `nil` value at the top of the stack.
```c++
void result = vm -> setNil();
```

---

### ━ vm::setBool()
##### @Objective: Pushes `bool` value at the top of the stack.
```c++
void result = vm -> setBool(bool value);
```