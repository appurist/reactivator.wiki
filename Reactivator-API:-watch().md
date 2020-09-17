## watch()
**Parameters:** `(obj, func)`

**Returns:** For convenience, this function also returns the `func` parameter. See Comments section below.

This function installs a _watch_, which notifies of changes to the `obj` parameter supplied. The `obj` argument must be a reactivator object, that is, an object which was returned by a previous call to either **[ref()](https://github.com/appurist/reactivator/wiki/Reactivator-API:-ref())** or **[reactive()](https://github.com/appurist/reactivator/wiki/Reactivator-API:-reactive())**.

### `func`: the callback function
The following is the function signature for the callback itself:

**Parameters:** `(old, val, prop, obj, label)`

None of the parameters are needed if the desire is only to be informed that `obj` has changed. Typically, especially in cases where ref() was used, only `old` and `val` are useful. However, for reactive() objects, in some cases the other parameters may be useful, such as in the case of the detailed console info provided in Example 2 below.  So here is a description of all of these parameters:

* `old` is the value prior to the reactive change notification
* `val` is the new value
* `prop` is the name of the field being changed. For watches on ref() objects, the `prop` will always be `"value"`, but for watches on `reactive()` objects, it will be the name of the object member field being changed.
* `obj` is the `ref` or `reactive` object being modified, itself.
* `label` is the additional name context, when dealing with changes to sub-fields under `obj`, for example the `"sub1"` in `obj.sub1.field1`.

### Additional Comments:

* NOTE: The parameters on this `watch()` function vary dramatically from Vue's `watch` and `watchEffect` functions.
* This function returns the `func` parameter, as a convenience for the caller. This allows anonymous lambda expressions to be captured for later use in an unwatch() call. See the use of `savedHandler` in the example below. This is also possible with syntax such as `watch(count, savedFunc = (old,val) => {` but in that case the `savedFunc` method would need to be declared previously, without initialization, adding to the burden of this call. That said, both forms remain available for use.
* It is also worth noting that the return value and `savedFunc` can be ignored entirely if a call to `unwatch` will not be required later.

### Example usage:
```javascript
import { ref, isRef, isReactive } from 'reactivator'

let count = ref(42)

count.value++;  // this one gets missed, no watch handler yet

let savedHandler = watch(count, (old,val) => {
  console.log(`count has changed from ${old} to ${val}`)
})

count.value++;  // this one is recorded by the watch above
count.value++;  // this one is recorded by the watch above

unwatch(count, savedHandler);

count.value++;  // this one gets missed
```
### Resulting output:
```bash
count has changed from 43 to 44
count has changed from 44 to 45
```
