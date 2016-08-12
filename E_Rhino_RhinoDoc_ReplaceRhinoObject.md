# RhinoDoc.ReplaceRhinoObject Event
 

Called if an object is about to be replaced. If both RhinoDoc.UndoActive() and RhinoDoc.RedoActive() return false, then immediately after the ReplaceObject event, there will be a DeleteObject event followed by an AddObject event. If either RhinoDoc.UndoActive() or RhinoDoc::RedoActive() return true, then immediately after the ReplaceObject event, there will be a DeleteObject event followed by an UndeleteObject event.

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static event EventHandler<RhinoReplaceObjectEventArgs> ReplaceRhinoObject
```

**VB**<br />
``` VB
Public Shared Event ReplaceRhinoObject As EventHandler(Of RhinoReplaceObjectEventArgs)
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_Rhino_DocObjects_RhinoReplaceObjectEventArgs">RhinoReplaceObjectEventArgs</a>)

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_RhinoDoc">RhinoDoc Class</a><br /><a href="N_Rhino">Rhino Namespace</a><br />