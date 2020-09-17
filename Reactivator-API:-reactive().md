## reactive()
**Parameters:** `(object)`

**Returns:** a reactive version (copy) of the specified object

This method wraps a JavaScript data object with a new object that provides reactivity.  It is similar to [the reactive() function in the Vue 3 Composition API](https://vue-composition-api-rfc.netlify.app/api.html#reactive).

**IMPORTANT**: The returned value is a _copy of_ the data, not the original data itself. All data access should be performed though the object returned, otherwise reactive observations may not generate for changes to the members.

### Example usage:
```javascript
import { reactive, watch, unwatch, dumpValue } from 'reactivator'

let state = reactive({field1: 42, field2: 'hello'})

function onStateChange(name, prop, old, val, obj) {
  let context = name ? 'state'+name : 'state'
  console.log(`${context}.${[prop]} has changed from ${dumpValue(old)} to ${dumpValue(val)}`)
}

state.field1 = 99;  // no watch installed yet

// Let's define a more complex watch handler for object and array changes
watch(state, onStateChange)

state.field1 = 100;
state.field3 = 'completely new';
state.field2 = 'Goodbye';

state.emptyArray = [  ];

state.newArray = [ 'one', 'two' ];
state.newArray.push('three');

state.sub1 = { sub1a: 'value1a', sub1b: 'value1b' };
state.sub1.sub1b = 'new1b';

unwatch(state, onChangeTest3); // now uninstall the watch
state.field1 = 101;

```
### Resulting output:
```bash
state.field1 has changed from 99 to 100
state.field3 has changed from undefined to 'completely new'
state.field2 has changed from 'hello' to 'Goodbye'
state.emptyArray has changed from undefined to [ ]
state.newArray has changed from undefined to ['one','two']
state.newArray.2 has changed from undefined to 'three'
state.newArray.length has changed from 3 to 3
state.sub1 has changed from undefined to [object Object]
state.sub1.sub1b has changed from 'value1b' to 'new1b'
state.field1 has changed from 100 to 101
```