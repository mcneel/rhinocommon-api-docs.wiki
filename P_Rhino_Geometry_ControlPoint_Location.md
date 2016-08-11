# ControlPoint.Location Property 
 

Gets or sets the location of the control point. Internally, Rhino stores the location of a weighted control-point as a pre-multiplied coordinate, but RhinoCommon always provides Euclidean coordinates for control-points, regardless of weight.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Point3d Location { get; set; }
```

**VB**<br />
``` VB
Public Property Location As Point3d
	Get
	Set
```


#### Property Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_ControlPoint">ControlPoint Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />