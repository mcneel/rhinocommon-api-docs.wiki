# ClassArrayObjRef Class
 

Represents a wrapper to an unmanaged "array" (list) of CRhinoObjRef instances. 
Wrapper for a C++ ON_ClassArray of CRhinoObjRef



## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Runtime.InteropWrappers.ClassArrayObjRef<br />
**Namespace:**&nbsp;<a href="N_Rhino_Runtime_InteropWrappers">Rhino.Runtime.InteropWrappers</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public sealed class ClassArrayObjRef : IDisposable
```

**VB**<br />
``` VB
Public NotInheritable Class ClassArrayObjRef
	Implements IDisposable
```

The ClassArrayObjRef type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_InteropWrappers_ClassArrayObjRef__ctor">ClassArrayObjRef()</a></td><td>
Initializes a new ClassArrayObjRef instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_InteropWrappers_ClassArrayObjRef__ctor_1">ClassArrayObjRef(IEnumerable(ObjRef))</a></td><td>
Initializes a new instances from a set of ObjRefs</td></tr></table>&nbsp;
<a href="#classarrayobjref-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_InteropWrappers_ClassArrayObjRef_Count">Count</a></td><td>
Gets the number of CRhinoObjRef instances in this array.</td></tr></table>&nbsp;
<a href="#classarrayobjref-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_InteropWrappers_ClassArrayObjRef_Add">Add</a></td><td>
Adds an ObjRef to the list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_InteropWrappers_ClassArrayObjRef_ConstPointer">ConstPointer</a></td><td>
Gets the const (immutable) pointer of this array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_InteropWrappers_ClassArrayObjRef_Dispose">Dispose</a></td><td>
Actively reclaims unmanaged resources that this instance uses.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_InteropWrappers_ClassArrayObjRef_NonConstPointer">NonConstPointer</a></td><td>
Gets the non-const pointer (for modification) of this array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_InteropWrappers_ClassArrayObjRef_ToNonConstArray">ToNonConstArray</a></td><td>
Copies the unmanaged array to a managed counterpart.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#classarrayobjref-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Runtime_InteropWrappers">Rhino.Runtime.InteropWrappers Namespace</a><br />