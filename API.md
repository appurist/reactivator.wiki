# Reactivator API

This library package includes a small number of methods that provide reactivity for data elements. While modeled after Vue, it is framework-agnostic and should support any data, stored anywhere.  However, the naming of methods will clash with those in Vue, and likely other frameworks, and since it provides a subset of other frameworks, it is assumed that this package will not be used in combination with other frameworks, at least within the same modules.

## Primary API Methods

`ref(data)    ` - This method wraps a simple scalar data element (such as a number or string) with an object that provides reactivity to that element.

`reactive(obj)` - This method replaces an object (with several members) with a Proxy object that provides reactivity to changes to that element.

`isRef(thing) `      - This method returns true if the parameter was previously returned from a call to `ref()` above.

`isReactive(thing)` - This method returns true if the parameter was previously returned from a call to `reactive()` above.

`watch(data, func)  `- This method watches `data` (which was returned from either `ref` or `reactive` above) for any changes and invokes the handler (`func`) supplied.

`unwatch(data, func)`- This method removes a previous watch on `data` where the handler supplied (`func`) matches the original `watch`.

`dumpValue(thing)   `- A convenience function that accepts a variable of any kind and returns a _simple_ text string representation for reporting.


