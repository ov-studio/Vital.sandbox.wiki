## ━ What's the Objective?

Vital increases your productivity by providing straightforward optimized custom Lua bindings for C++ interface.

Looking to embed `lua` in your game project? game engine? sandbox (multiple lua resources?)? Don't worry, we've crafted it to suite the requirements of various projects.

Our abstraction layer supports creation/management of multiple vm's, custom error handling, dynamic interface bindings; Just embed and get started!

## ━ How to get started?

Good question, head over to [**Binding**](https://github.com/ov-studio/Vital.sandbox/wiki/API:-Lua:-Binding) and attach an error handler as per requirements. For example:
```c++
Vital::Lua::API::onErrorHandle([](std::string& err) -> void {
    std::cout << "\nError" << err;
});
```