In order to run any JavaScript code in SpiderMonkey you need a runtime. If you were writing native JSAPI code your application will look something like this:
```C++
#include <jsapi.h>
int main() {
  JS_Init();
  JSRuntime* rt = JS_NewRuntime(8 * 1024 * 1024);
  // ... your application code goes here
  JS_DestroyRuntime(rt);
  JS_Shutdown();
}
```