```c++
#include <iostream>
#include "libjsapi.h"

int main() {
  rs::jsapi::Runtime rt;
  rs::jsapi::Global::DefineFunction(rt, "echo",
    [](JSContext* cx, unsigned argc, JS::Value* vp) {
      auto args = JS::CallArgsFromVp(argc, vp);
    },
  return 0;
}
```