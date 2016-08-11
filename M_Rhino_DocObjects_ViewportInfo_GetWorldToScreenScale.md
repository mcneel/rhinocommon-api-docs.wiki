# ViewportInfo.GetWorldToScreenScale Method 
 

Gets the scale factor from point in frustum to screen scale.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public double GetWorldToScreenScale(
	Point3d pointInFrustum
)
```

**VB**<br />
``` VB
Public Function GetWorldToScreenScale ( 
	pointInFrustum As Point3d
) As Double
```


#### Parameters
&nbsp;<dl><dt>pointInFrustum</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />point in viewing frustum.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />number of pixels per world unit at the 3d point.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ViewportInfo">ViewportInfo Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />