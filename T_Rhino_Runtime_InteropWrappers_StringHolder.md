# StringHolder Class
 

This class is used to pass strings back and forth between managed and unmanaged code. This should not be be needed by plug-ins. 
If you are just dealing with an ON_wString*, use <a href="T_Rhino_Runtime_InteropWrappers_StringWrapper">StringWrapper</a>



## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Runtime.InteropWrappers.StringHolder<br />
**Namespace:**&nbsp;<a href="N_Rhino_Runtime_InteropWrappers">Rhino.Runtime.InteropWrappers</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class StringHolder : IDisposable
```

**VB**<br />
``` VB
Public Class StringHolder
	Implements IDisposable
```

The StringHolder type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_InteropWrappers_StringHolder__ctor">StringHolder</a></td><td>
Constructor</td></tr></table>&nbsp;
<a href="#stringholder-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_InteropWrappers_StringHolder_ConstPointer">ConstPointer</a></td><td>
C++ pointer used to access the ON_wString, managed plug-ins should never need this.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_InteropWrappers_StringHolder_Dispose">Dispose()</a></td><td>
IDispose implementation</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_InteropWrappers_StringHolder_Dispose_1">Dispose(Boolean)</a></td><td>
Called by Dispose and finalizer</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_InteropWrappers_StringHolder_Finalize">Finalize</a></td><td>
Destructor
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_InteropWrappers_StringHolder_GetString">GetString</a></td><td>
Gets managed string from unmanaged ON_wString pointer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_InteropWrappers_StringHolder_NonConstPointer">NonConstPointer</a></td><td>
C++ pointer used to access the ON_wString, managed plug-ins should never need this.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_InteropWrappers_StringHolder_ToString">ToString</a></td><td>
Marshals unmanaged ON_wString to a managed .NET string
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#stringholder-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Runtime_InteropWrappers">Rhino.Runtime.InteropWrappers Namespace</a><br />