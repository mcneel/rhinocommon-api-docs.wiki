# Interop.RhinoObjectFromPointer Method 
 

Constructs a RhinoCommon Rhino object from an unmanaged C++ RhinoObject pointer.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static RhinoObject RhinoObjectFromPointer(
	IntPtr pRhinoObject
)
```

**VB**<br />
``` VB
Public Shared Function RhinoObjectFromPointer ( 
	pRhinoObject As IntPtr
) As RhinoObject
```


#### Parameters
&nbsp;<dl><dt>pRhinoObject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />The original pointer.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a><br />A new Rhino object, or null if the pointer was invalid or <a href="http://msdn2.microsoft.com/en-us/library/c61h0w61" target="_blank">Zero</a>.

## See Also


#### Reference
<a href="T_Rhino_Runtime_Interop">Interop Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />