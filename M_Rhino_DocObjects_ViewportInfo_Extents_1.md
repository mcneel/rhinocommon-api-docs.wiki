# ViewportInfo.Extents Method (Double, Sphere)
 

Extends this viewport view to include a sphere. 
Use Extents() as a quick way to set a viewport to so that bounding volume is inside of a viewports frustrum. The view angle is used to determine the position of the camera.


**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Extents(
	double halfViewAngleRadians,
	Sphere sphere
)
```

**VB**<br />
``` VB
Public Function Extents ( 
	halfViewAngleRadians As Double,
	sphere As Sphere
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>halfViewAngleRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />1/2 smallest subtended view angle in radians.</dd><dt>sphere</dt><dd>Type: <a href="T_Rhino_Geometry_Sphere">Rhino.Geometry.Sphere</a><br />A sphere in 3d world coordinates.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the operation succeeded; otherwise, false.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ViewportInfo">ViewportInfo Class</a><br /><a href="Overload_Rhino_DocObjects_ViewportInfo_Extents">Extents Overload</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />