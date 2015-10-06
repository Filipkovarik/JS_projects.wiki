#TapWrap.js

Adds a wrapper for property manipulation, using chained function notation:

#####    TapWrap(i) or Object.prototype.tapWrap()
Wraps the specified object in a TapWrap instance.

#####    TapWrap.prototype.val()
Return the previously wrapped object.

#####    TapWrap.prototype.set(key,val,[key2,val2,[key3, val3...]])
Sets the key-value pairs of the wrapped object to the ones specified in the arguments, returns the TapWrap instance.

#####    TapWrap.prototype.set(obj)
Sets all key-value pairs present in obj into the wrapped object.

#####    TapWrap.prototype.tap(func,args,val)
If func is a function, then:
   Calls func with the wrapped object as the context, and args as arguments
else
   calls the func property of the wrapped object with the wrapped object as the context, and args as the arguments
If val is true-ish, returns the return value from the previous function, else returns the TapWrap instance.

Example: <pre>
     var myObj=TapWrap(Object.create(null))
     .set("Foo","bar").set({lorem:"ipsum"})
     .tap(function(){console.log(this)})
     .val() </pre>