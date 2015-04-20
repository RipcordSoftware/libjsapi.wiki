In order to run any JavaScript code in SpiderMonkey you need a runtime. If you were writing native JSAPI code your application will look something like this:
```C++
#include <jsapi.h>
int main() {
  JS_Init();
  JSRuntime* rt = JS_NewRuntime(8 * 1024 * 1024);
  // ... a bunch of other JSAPI boilerplate goes here
  JS_DestroyRuntime(rt);
  JS_Shutdown();
  return 0;
}
```
To get to the next step of actually running JavaScript requires quite a bit more heavy lifting, you can view the complete Mozilla example [[here|https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey/JSAPI_User_Guide]]. In the main JSAPI is implemented as a C style API and doesn't observe C++ idioms like RAII or even object orientation.

To spin up `libjsapi` the code above becomes:
```c++
#include "libjsapi.h"
int main() {
  rs::jsapi::Runtime rt;
  return 0;
}
```
The libjsapi `Runtime` class handles the library init, allocates a `JSRuntime`, allocates a default `JSContext`,  exposes a bunch of useful methods and when you are done it destroys the context and runtime and shuts down SpiderMonkey.

By adding one more line of code to this example we can start running some JavaScript inside our application:
```c++
#include "libjsapi.h"
int main() {
  rs::jsapi::Runtime rt;
  rt.Evaluate("var zero = 0;");
  return 0;
}
```
This trivial example hides all the JSAPI boilerplate and gives us something we can invoke relatively easily. Underneath the covers `libjsapi` is managing the runtime and default context objects so you don't have to.

With `libjsapi` you will be able to:
* Execute any valid JavaScript
* Invoke JavaScript methods from C++
* Expose C++ methods to JavaScript
* Expose C++ objects to JavaScript
* Consume JavaScript objects in C++
* Handle errors with C++ exceptions
* Create any number of Runtimes and Contexts - simultaneously on multiple threads

The is one major caveat when using a Runtime (and JSRuntime) in your application - YOU CAN ONLY INITIALIZE JSAPI ONCE. The following code will most likely core dump:
```c++
#include "libjsapi.h"
int main() {
  { rs::jsapi::Runtime rt1; }
  { rs::jsapi::Runtime rt2; }
  return 0;
}
```
However the following is perfectly acceptable:
```c++
#include "libjsapi.h"
int main() {
  rs::jsapi::Runtime rt1;
  { rs::jsapi::Runtime rt2; }
  return 0;
}
```