## computed()
**Parameters:** `(data, func)`  _for most uses_

**Parameters:** `(func)`   _when using a lambda function and a context is not required, as in Example 2 below_

**Returns:** reference to reactive data object

This method is similar to [ref()](https://github.com/appurist/reactivator/wiki/Reactivator-API:-ref()) in that it wraps a something with an object that provides reactivity to that thing, but differs in that a _function_ is wrapped rather than a _data element_ of some kind. Instead of providing reactive read-write access to a data element, reactive read-only access is provided to _an expression_, returned from the specified function.

**IMPORTANT**: As the name would imply, the returned value is a _reference to_ the data, not the data itself. All reactive references to the function return value must be performed though the `.value` member of the reference returned.

### Example 1
#### Using a single reactivator `ref` for the the expression.
In this case, the reactive data element is passed as `context` to the expression function, therefore can be accessed via `context.value`.
```javascript
import { ref, computed } from 'reactivator'

let testRef = ref(42)
function addOne(context) {
  return context.value + 1;
}
let computedAdd = computed(testRef, addOne);

console.log('testRef: should start with 42 and 43:', testRef.value, computedAdd.value);

testRef.value = 100;
console.log('testRef: should be 100 and 101:', testRef.value, computedAdd.value);

testRef.value += 10;
console.log('testRef: should be 110 and 111:', testRef.value, computedAdd.value);
```
### Example 1 Output:
```bash
testRef: should start with 42 and 43: 42 43
testRef: should be 100 and 101: 100 101
testRef: should be 110 and 111: 110 111
```
### Example 2
#### Using a lambda function to provide a computed value from the function's context
Note that in this example, the function does not receive a `context` parameter since none was provided on the `computed` call. The lambda function does not provide a closure, therefore it relies on whatever `this` context was present when it was defined.
```javascript
import { computed } from 'reactivator'

let lambdaValue = 12;
let computedSubtract = computed(() => {
  return lambdaValue - 1;
});

console.log('lambda: should start with 12 and 11:', lambdaValue, computedSubtract.value);
lambdaValue = 100;
console.log('lambda: should be 100 and 99:', lambdaValue, computedSubtract.value);
lambdaValue += 10;
console.log('lambda: should be 110 and 109:', lambdaValue, computedSubtract.value);
```
### Example 2 Output:
```bash
lambda: should start with 12 and 11: 12 11
lambda: should be 42 and 41: 100 99
lambda: should be 52 and 51: 110 109
```
### Example 3
#### Using a reactivator `reactive` instance for the the expression function.
This is more like the first example in that a reactive data element is provided for context, however in this case the whole object is reactive.
```javascript
import { reactive, computed } from 'reactivator'

let testObj = reactive({textField: 'Hello', numField: 100})
function combineFields(context) {
  return context.textField + ' #' + context.numField;
}
let computedCombine = computed(testObj, combineFields)

console.log(`testObj: should start with 'Hello #100':`, computedCombine.value);
testObj.numField++;
console.log(`testObj: should be 'Hello #101':`, computedCombine.value);
testObj.numField = 999;
testObj.textField = 'Goodbye';
console.log(`testObj: should be 'Goodbye #999':`, computedCombine.value);
```
### Example 3 Output:
```bash
testObj: should start with 'Hello #100': Hello #100
testObj: should be 'Hello #101': Hello #101
testObj: should be 'Goodbye #999': Goodbye #999
```