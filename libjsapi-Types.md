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