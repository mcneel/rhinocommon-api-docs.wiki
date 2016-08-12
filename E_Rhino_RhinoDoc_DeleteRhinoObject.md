# RhinoDoc.DeleteRhinoObject Event
 

Called if an object is deleted. At some later point the object can be un-deleted.

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static event EventHandler<RhinoObjectEventArgs> DeleteRhinoObject
```

**VB**<br />
``` VB
Public Shared Event DeleteRhinoObject As EventHandler(Of RhinoObjectEventArgs)
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_Rhino_DocObjects_RhinoObjectEventArgs">RhinoObjectEventArgs</a>)

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_RhinoDoc">RhinoDoc Class</a><br /><a href="N_Rhino">Rhino Namespace</a><br />