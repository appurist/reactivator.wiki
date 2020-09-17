## watch()
**Parameters:** `(obj, func)`

**Returns:** For convenience, this function also returns the `func` parameter. See Comments section below.

This function installs a _watch_, which notifies of changes to the `obj` parameter supplied. The argument must be a reactivator object, meaning one which was returned from either **[ref()](https://github.com/appurist/reactivator/wiki/Reactivator-API:-ref())** or **[reactive()](https://github.com/appurist/reactivator/wiki/Reactivator-API:-reactive())**.

### Callback function signature: handler(

### Comments:

This function returns the `func` parameter, as a convenience for the caller. This allows anonymous lambda expressions to be captured for later use in an unwatch() call. See the use of `savedHandler` in the example below.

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
