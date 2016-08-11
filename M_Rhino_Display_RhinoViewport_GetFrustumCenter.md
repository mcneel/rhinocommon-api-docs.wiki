# RhinoViewport.GetFrustumCenter Method 
 

Returns world coordinates of frustum's center.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool GetFrustumCenter(
	out Point3d center
)
```

**VB**<br />
``` VB
Public Function GetFrustumCenter ( 
	<OutAttribute> ByRef center As Point3d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>center</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The center coordinate is assigned to this out parameter if this call succeeds.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the center was successfully computed.

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoViewport">RhinoViewport Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />