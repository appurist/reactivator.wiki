## ref()
**Parameters:** `(data)`

**Returns:** reference to reactive data object

This method wraps a simple scalar data element (such as a number or string, something other than an object or array) with an object that provides reactivity to that element.  It is similar to [the ref() function in the Vue 3 Composition API](https://vue-composition-api-rfc.netlify.app/api.html#ref).

**IMPORTANT**: As the name would imply, the returned value is a _reference to_ the data, not the data itself. All data access is performed though the `.value` member of the reference returned.

### Example usage:
```javascript
import { ref, watch } from 'reactivator'

let count = ref(42)

console.log("Starting count is", count.value)
watch(count, (old, val) => {
  console.log(`count has changed from ${old} to ${val}`)
})
count.value++;
count.value++;
```
### Resulting output:
```bash
Starting count is 42
count has changed from 42 to 43
count has changed from 43 to 44
```