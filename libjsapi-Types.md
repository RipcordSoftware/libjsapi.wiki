`libjsapi` introduces three new class types to make dealing with JSAPI a bit easier:

* Object
* DynamicObject
* DynamicArray

Each of these classes creates a `rs::jsapi::Value` instance via a factory Create() function. The parameters for each of these functions can be broken down into:
* getter callbacks
* setter callbacks
* finalizer callbacks
* length callbacks (for array)

The callbacks are implemented using `std::function` which means they accept C++ 11 lambdas with closures.

The signature of `Object::Create` looks like:
```c++
static bool Create(
        Context& cx, 
        std::initializer_list<const char*> properties,
        GetCallback getter, 
        SetCallback setter,
        std::initializer_list<Function> functions,
        FinalizeCallback finalizer,
        Value& obj);
```