# HiddenLineDrawing.BoundingBox Method 
 

Get tight bounding box of the hidden line drawing.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public BoundingBox BoundingBox(
	bool includeHidden
)
```

**VB**<br />
``` VB
Public Function BoundingBox ( 
	includeHidden As Boolean
) As BoundingBox
```


#### Parameters
&nbsp;<dl><dt>includeHidden</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Include hidden objects.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_BoundingBox">BoundingBox</a><br />The tight bounding box.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_HiddenLineDrawing">HiddenLineDrawing Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />