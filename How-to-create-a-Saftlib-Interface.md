# How to create a Saftlib Interface

## Recipe
1. Get the requirements from the user and make sure you provide (only) the necessary methods and properties.
2. Create an interface (XML) file (saftlib/interfaces).
3. Add the interface file to the makefile (saftlib/interfaces/makefile.am).
4. Implement the driver (saftlib/drivers).
5. Add the driver files to the top makefile (saftlib/makefile.am).

## How to create an interface file
* An interface can have methods and (constant) properties.
* A Method may issue a write or a read. Please call it WriteMethodName or ReadMethodName.
* Non-constant proprieties can provide a write and a read access. Please call your access functions SetPropertyName or GetPropertyName. If a property gets read you will get a cached copy of the value. Each readable property will also provide a signal, to indicate that the value has changed. Be aware that constantly polling a property (in a loop) is pitfall, because the value (of the cached copy) will never change.
* Constant proprieties are initialized at start-up and they never change. Thus there is no signal for that.
* Please avoid write-only properties. This is not supported, expose a write method instead.



