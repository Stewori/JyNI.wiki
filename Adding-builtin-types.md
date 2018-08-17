TODO structure, finish and generally tidy up

If you wish to add your own type to the possible types, there are many things you need to do

# Classpath Macro
First you need to define the macro, it should be of the form `pack_<Name>` where `<Name>` is what you want to refer to it as in the macro's. The macro should resolve to the classpath to the class you want to add. Here is an example for AbstractDict:  
`#define pack_pyAbstractDict        "org/python/core/AbstractDict"`  
The inner class (KeysIter) can be accessed like this:  
`#define pack_KeysIter              "org/python/core/AbstractDict$KeysIter"`  
  
If you don't want to be able to convert the java object to a PyObject in C, you may be done here, but I'm not sure. The rest of this guide may also be required to allow garbage collection to work properly. If you want it to be possible to convert it to a PyObject, then you definitely need to follow the rest of the guide.  
# Builtin Index Macro
An index must be assigned in JyNI.h, around line 880 there is a list of indexes, these should take the form `TME_INDEX_<Name>`. the `<Name>` doesn't need to be the same as in previous parts, but it is helpful to make it clear what the index refers to.  
`#define TME_INDEX_Dict                  30`  
`#define TME_INDEX_KeysIter              31`  
When you add macro's, they need to have unique indexes and `TME_INDEX_BaseObject` must be left as the last index in the list. You must also increment the `builtinTypeCount` macro which can be found at the top of the list.  
# Builtin Types Array
TODO at this point my knowledge is lacking, the rest of this guide is dubious at best.  
  
Now you must add to the builtinTypes array, this can be found in JyNI.c in the initBuiltinTypes() function around line 700. There is a comment there which explains a little about what this list is. You will add a code block that looks something like this:  
```
builtinTypes[TME_INDEX_KeysIter].py_type = &PyDictIterKey_Type;
builtinTypes[TME_INDEX_KeysIter].jy_class = KeysIterClass;
builtinTypes[TME_INDEX_KeysIter].flags = JY_TRUNCATE_FLAG_MASK;
PyDictIterKey_Type.tp_flags |= Jy_TPFLAGS_DYN_OBJECTS;
```  
The details will be different depending on what it is that you are adding. For instance, some classes need to sync some values, in which case you will have something like this:  
```
builtinTypes[TME_INDEX_Set].py_type = &PySet_Type;
builtinTypes[TME_INDEX_Set].jy_class = pySetClass;
builtinTypes[TME_INDEX_Set].flags = JY_TRUNCATE_FLAG_MASK | JySYNC_ON_INIT_FLAGS;
builtinTypes[TME_INDEX_Set].truncate_trailing = sizeof(Py_ssize_t);
builtinTypes[TME_INDEX_Set].sync = malloc(sizeof(SyncFunctions));
builtinTypes[TME_INDEX_Set].sync->jyInit = NULL;//(jyInitSync) JySync_Init_JySet_From_PySet;
builtinTypes[TME_INDEX_Set].sync->pyInit = (pyInitSync) JySync_Init_PySet_From_JySet;
PySet_Type.tp_flags |= Jy_TPFLAGS_DYN_OBJECTS;
```  
some classes sync all of their contents, in which case you will have something like this:  
```  
builtinTypes[TME_INDEX_Tuple].py_type = &PyTuple_Type;
builtinTypes[TME_INDEX_Tuple].jy_class = pyTupleClass;
builtinTypes[TME_INDEX_Tuple].jy_subclass = pyTupleCPeerClass;
builtinTypes[TME_INDEX_Tuple].flags = JySYNC_ON_INIT_FLAGS;
builtinTypes[TME_INDEX_Tuple].sync = malloc(sizeof(SyncFunctions));
builtinTypes[TME_INDEX_Tuple].sync->jyInit = (jyInitSync) JySync_Init_JyTuple_From_PyTuple;
builtinTypes[TME_INDEX_Tuple].sync->pyInit = (pyInitSync) JySync_Init_PyTuple_From_JyTuple;
PyTuple_Type.tp_flags |= Jy_TPFLAGS_DYN_OBJECTS;
```

