# RhinoViewport.GetDepth Method (Point3d, Double)
 

Gets clipping distance of a point.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool GetDepth(
	Point3d point,
	out double distance
)
```

**VB**<br />
``` VB
Public Function GetDepth ( 
	point As Point3d,
	<OutAttribute> ByRef distance As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A 3D point.</dd><dt>distance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A computed distance is assigned to this out parameter if this call succeeds.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the point is ing the view frustum and near_dist/far_dist were set. false if the bounding box does not intesect the view frustum.

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoViewport">RhinoViewport Class</a><br /><a href="Overload_Rhino_Display_RhinoViewport_GetDepth">GetDepth Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />