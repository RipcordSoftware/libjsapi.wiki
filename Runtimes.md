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
To get to the next step of actually running JavaScript requires quite a bit more heavy lifting, you can view the complete Mozilla example [[here|https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey/JSAPI_User_Guide]. In the main JSAPI is implemented as a C style API and doesn't observe C++ idioms like RAII - this makes it difficult to write trouble free code for.