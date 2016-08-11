# RhinoObject.InVisualAnalysisMode Method (VisualAnalysisMode)
 

Reports if a visual analysis mode is currently active for an object.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool InVisualAnalysisMode(
	VisualAnalysisMode mode
)
```

**VB**<br />
``` VB
Public Function InVisualAnalysisMode ( 
	mode As VisualAnalysisMode
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>mode</dt><dd>Type: <a href="T_Rhino_Display_VisualAnalysisMode">Rhino.Display.VisualAnalysisMode</a><br />The mode to check for. 
Use null if you want to see if any mode is active.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the specified analysis mode is active; otherwise false.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_RhinoObject">RhinoObject Class</a><br /><a href="Overload_Rhino_DocObjects_RhinoObject_InVisualAnalysisMode">InVisualAnalysisMode Overload</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />