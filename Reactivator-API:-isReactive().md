## isReactive()
**Parameters:** `(obj)`

**Returns:** `true` if the specified argument (`obj`) was previously returned by [reactive()](https://github.com/appurist/reactivator/wiki/Reactivator-API:-reactive())

This boolean method can be used to check if an object is a reactivator [**reactive**](https://github.com/appurist/reactivator/wiki/Reactivator-API:-reactive()) object.

### Example usage:
```javascript
import { ref, isRef, isReactive } from 'reactivator'

const THING = { field1: 42, field2: 'hello'}
let thing = reactive(THING)

console.log("isReactive(THING) is", isReactive(THING));
console.log("isReactive(thing) is", isReactive(thing));
console.log("isRef(thing) is", isRef(thing)); 
```
### Resulting output:
```bash
isReactive(THING) is false
isReactive(thing) is true
isRef(thing) is false
```