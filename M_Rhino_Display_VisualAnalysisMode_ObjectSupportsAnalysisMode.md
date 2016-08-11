# VisualAnalysisMode.ObjectSupportsAnalysisMode Method 
 

Gets a value indicating if this visual analysis mode can be used on a given Rhino object.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public virtual bool ObjectSupportsAnalysisMode(
	RhinoObject obj
)
```

**VB**<br />
``` VB
Public Overridable Function ObjectSupportsAnalysisMode ( 
	obj As RhinoObject
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_Rhino_DocObjects_RhinoObject">Rhino.DocObjects.RhinoObject</a><br />The object to be tested.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if this mode can indeed be used on the object; otherwise false.

## See Also


#### Reference
<a href="T_Rhino_Display_VisualAnalysisMode">VisualAnalysisMode Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />