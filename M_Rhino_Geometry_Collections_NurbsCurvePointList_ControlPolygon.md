# NurbsCurvePointList.ControlPolygon Method 
 

Constructs a polyline through all the control points. Note that periodic curves generate a closed polyline with <i>fewer</i> points than control-points.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Polyline ControlPolygon()
```

**VB**<br />
``` VB
Public Function ControlPolygon As Polyline
```


#### Return Value
Type: <a href="T_Rhino_Geometry_Polyline">Polyline</a><br />A polyline connecting all control points.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_NurbsCurvePointList">NurbsCurvePointList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />