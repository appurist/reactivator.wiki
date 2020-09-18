## unwatch()
**Parameters:** `(obj, func)`

In the case of `unwatch`, the two parameters must match those passed to an earlier call to **[`watch()`](https://github.com/appurist/reactivator/wiki/Reactivator-API:-watch())**.

**Returns:** n/a (`undefined`)

This function removes a previously installed [`watch()`](https://github.com/appurist/reactivator/wiki/Reactivator-API:-watch()), which halts notifications of changes to the `obj` parameter supplied. Both the `obj` and `func` arguments must match those passed to `watch()`, or the watch function will not be disabled.

### Simple example usage:
```javascript
import { ref, watch, unwatch } from 'reactivator'

let count = ref(42);

console.log("Starting count is", count.value);

count.value++;  // watch not installed yet, this change missed (43)

let saved = watch(count, (old, val) => {
  console.log(`count has changed from ${old} to ${val}`)
})

count.value++;  // observed as 43 -> 44
count.value++;  // observed as 44 -> 45

unwatch(count, saved);

count.value++;  // watch uninstalled, this change missed (46)
```
### Resulting output:
```bash
Starting count is 42
count has changed from 43 to 44
count has changed from 44 to 45
```
