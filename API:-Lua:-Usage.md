## ━ What's the Objective?

Vital increases your productivity by providing straightforward optimized custom Lua bindings for C++ interface.

Looking to embed `lua` in your game project? game engine? sandbox (multiple lua resources?)? Don't worry, we've crafted it to suite the requirements of various projects.

Our abstraction layer supports creation/management of multiple vm's, custom error handling, dynamic interface bindings; Just embed and get started!

## ━ How to get started?

1. Attach an error handler as per requirements as per [**binding**](https://github.com/ov-studio/Vital.sandbox/wiki/API:-Lua:-Binding).

    For example an error handler that prints the outputs to console would look something similar:
    ```c++
    Vital::Lua::API::onErrorHandle([](std::string& err) -> void {
        std::cout << "\nError" << err;
    });
    ```
2. Bind your C++ functions that you prefer to expose to Lua as per [**binding**](https://github.com/ov-studio/Vital.sandbox/wiki/API:-Lua:-Binding).
    
    For example a Lua function called `greetMe` that greets by accepting name as parameter would look something similar:
    ```lua
    local result = greetMe("Aviril")
    print(result) --"Hello Aviril"
    local result = greetMe("Аниса")
    print(result) --"Hello Аниса"
    local result = greetMe("Tron")
    print(result) --"Hello Tron"
    local result = greetMe("Mario")
    print(result) --"Hello Mario"
    ```
    ```c++
    bind("__G", "greetMe", [](vital_ref* ref) -> int {
        auto vm = fetchVM(ref); // Fetches vm by state's reference
        std::string name = vm -> getString(-1) // Get the topmost, i.e, string from the vm's stack
        std::string result = "Hello " + name; // Create a result "Hello <name>"
        vm -> setString(result); // Push the result to vm's stack
        return 1; // Number of values to return as result to the caller, in this case its just 1 value 'result'
    });
    ```
3. Since we've got error handler and our bindings ready, its time to boot them as indicated below:
    ```c++
    Vital::Lua::API::boot(); // Boots the bindings and custom libraries provided by Vital
    ```
4. Hurray! Its finally time to create a VM and test our application:
    ```c++
    auto testVM = new Vital::Lua::create();
    std::string testString = R"(
        local result = greetMe("Aviril")
        print(result) --"Hello Aviril"
        local result = greetMe("Аниса")
        print(result) --"Hello Аниса"
        local result = greetMe("Tron")
        print(result) --"Hello Tron"
        local result = greetMe("Mario")
        print(result) --"Hello Mario"
    )";
    testVM -> loadString(testString); // Executes our string on the vm
    ```