# RhinoViewport.SetProjection Method 
 

Set viewport to a defined projection.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool SetProjection(
	DefinedViewportProjection projection,
	string viewName,
	bool updateConstructionPlane
)
```

**VB**<br />
``` VB
Public Function SetProjection ( 
	projection As DefinedViewportProjection,
	viewName As String,
	updateConstructionPlane As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>projection</dt><dd>Type: <a href="T_Rhino_Display_DefinedViewportProjection">Rhino.Display.DefinedViewportProjection</a><br />The "standard" projection type.</dd><dt>viewName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />If not null or empty, the name is set.</dd><dt>updateConstructionPlane</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the construction plane is set to the viewport plane.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful.

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoViewport">RhinoViewport Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />