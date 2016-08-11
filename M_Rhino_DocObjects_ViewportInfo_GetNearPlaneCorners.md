# ViewportInfo.GetNearPlaneCorners Method 
 

Gets the corners of near clipping plane rectangle. 4 points are returned in the order of bottom left, bottom right, top left, top right.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Point3d[] GetNearPlaneCorners()
```

**VB**<br />
``` VB
Public Function GetNearPlaneCorners As Point3d()
```


#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a>[]<br />Four corner points on success. Empty array if viewport is not valid.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ViewportInfo">ViewportInfo Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />