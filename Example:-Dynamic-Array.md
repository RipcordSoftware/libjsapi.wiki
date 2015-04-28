In JSAPI arrays are static objects: you must size and populate them in advance. With `libjsapi` we have added the concept of the dynamic array implemented in the DynamicArray class.

The `libjsapi` DynamicArray is **not** really a JS array at all, it is implemented as an object which assumes that access via [ ] is a index and also exposes a `length` read-only property. So the following JS code will work as you expect:

```javascript
for (var i = 0; i < arr.length; ++i) {
  alert(arr[i]);
}
```

