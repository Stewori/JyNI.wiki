# JNI general guide
For a general guide on JNI, [this tutorial](http://www3.ntu.edu.sg/home/ehchua/programming/java/JavaNativeInterface.html) is quite helpful, but here is a brief overview.

The environment pointer `(*env)` contains all the methods to interact with the JVM, these methods require some inputs so they can know what class/object/method/field you want. This information is normally obtained with additional JNI calls, for instance:
```C
jclass thisClass = (*env)->GetObjectClass(env, thisObj);
jfieldID fidNumber = (*env)->GetFieldID(env, thisClass, "number", "I");
jint number = (*env)->GetIntField(env, thisObj, fidNumber);
```
However, JNI calls into the JVM are quire slow. To reduce the number of calls needed each time a function is run, JyNI aims to cache much of this information such that the above code simplifies to:
```C
jint number = (*env)->GetIntField(env, thisObj, fidNumber);
```


# Caching class/method/field ID's
Caching variables depends a little on what type of variable they are, as does the naming convention, but there are three locations where every variable must be added for it to be accessible in C. Further information is available in [this comment](https://github.com/Stewori/JyNI/issues/11#issuecomment-309292893).
## Notes on the Table
### `<Type>`
`<Type>`, `<ReturnType>` etc do not refer to types in the usual sense, the entries in these locations will be processed by macros which can't deal with the usual built in types. A [table is provided](https://github.com/Stewori/JyNI/wiki/How-to-access-java-classes,-objects,-methods,-fields-from-C#types-1) to map what you should enter into the macro's to the actual type, it is not complete but it gives a general idea (feel free to add to it if an important entry is missing).
### `<ClassName>`
The `<ClassName>` is also not always simply the class's name (although in most cases it is), there is a mapping in JyNI_JNI.h which tells the macro's what exact class each `<ClassName>` maps to. For instance, pyDict maps to "org/python/core/PyDictionary". This is the same mapping that the `<type>`s are drawn from. Adding to this list is complicated and a [guide](https://github.com/Stewori/JyNI/wiki/Adding-builtin-types) is provided.

In most cases it should be fairly obvious what class each `<ClassName>` maps to, the first character is lower case in all the macro's and ID's, it is camel case after the first character. This is sort of a hybrid of python and java style guides.
### `<ConstructorIdentifier>`
In java, constructors can be overloaded such that different constructors are called depending on the arguments passed, this doesn't translate well to C. The `<ConstructorIdentifier>` exists to allow different constructors for the same object to be specified and called in C, you can set this identifier to whatever you want (so long as it's only upper/lower case letters).
## Table
Thing to add | JNI_JyNI.h entry | JNI_JyNI.c entry 1 | JNI_JyNI.c entry 2
-|-|-|-
class `<ClassName>` | `extern jclass <className>Class;` | `jclass <className>Class;` | `JNI_CLASS(<className>)`
constructor on class `<ClassName>`| `extern jmethodID <className>_<ConstructorIdentifier>;` | `jmethodID <className>_<ConstructorIdentifier>;` | `JNI_CONSTRUCTOR(<className>, <ConstructorIdentifier>, <Arg1Type>, <Arg2Type>...)`
method `<MethodName>` on class `<ClassName>`| `extern jmethodID <className>_<MethodName>;` | `jmethodID <className>_<MethodName>;` | `JNI_METH_CLASS(<className>, <MethodName>, <ReturnType>, <Arg1Type>, <Arg2Type>...)`
static method `<MethodName>` on class `<ClassName>`| `extern jmethodID <className>_<MethodName>;` | `jmethodID <className>_<MethodName>;` | `JNI_METH_STATIC(<className>, <MethodName>, <ReturnType>, <Arg1Type>, <Arg2Type>...)`
Field `<FieldName>` on class `<ClassName>`| `extern jfieldID <className>_<FieldName>Field;` | `jmethodID <className>_<FieldName>Field;` | `JNI_FIELD(<className>, <FieldName>, <Type>)`
Static field `<FieldName>` on class `<ClassName>`| `extern jfieldID <className>_<FieldName>Field;` | `jmethodID <className>_<FieldName>Field;` | `JNI_FIELD_STATIC(<className>, <FieldName>, <Type>)`

## Types
Actual Type | Entry in Macros
-|-
`<primativeType>` | `<primativeType>`
`int`|`int`
`<ActualType>[]` | `<EntryInMacrosType> array`
`int[]`|`int array`
`Py<Something> *` |`py<Something>`
`PyObject *`|`pyObject`
`String`|`string`





# Calling Methods Hints

Now that the required information is cached, you can call the methods. Detail on how to do this is provided in the [JNI tutorial](http://www3.ntu.edu.sg/home/ehchua/programming/java/JavaNativeInterface.html), however there are a few tips and JyNI specific notes.

It is very important to pay attention to the types involved, if you try to call a method with return type `int` using the JNI function `(*env)->CallObjectMethod()` then your code will not work and the error messages may not be very 
helpful.

It is also worth noting that `PyObject *` in C is not the same as a jython PyObject in java, you cannot simply pass a `PyObject *` to a java method via JNI and expect a jython PyObject to arrive in java. Helpful translation functions are provided: `JyNI_JythonPyObject_FromPyObject(PyObject *p)` and `JyNI_JythonPyObject_AsPyObject(jobject p)`. Here is an example of the usage of these functions:
```C
static PyObject *someFunction(PyFileObject *f)
{
    // Turn the PyObject * into a jython PyObject
    jobject jf = JyNI_JythonPyObject_FromPyObject(f);
    // Pass the jython PyObject into a static method which will return some other jython PyObject
    jobject result = (*env)->CallStaticObjectMethod(env, ClassNameClass, ClassName_MethodName, jf);
    // Turn the jython PyObject into a PyObject *
    PyObject *pResult = JyNI_JythonPyObject_AsPyObject(result);
    // Return the PyObject *
    return pResult;
}
```