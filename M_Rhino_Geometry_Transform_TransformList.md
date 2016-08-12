# Transform.TransformList Method 
 

Given a list, an array or any enumerable set of points, computes a new array of tranformed points.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point3d[] TransformList(
	IEnumerable<Point3d> points
)
```

**VB**<br />
``` VB
Public Function TransformList ( 
	points As IEnumerable(Of Point3d)
) As Point3d()
```


#### Parameters
&nbsp;<dl><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />A list, an array or any enumerable set of points to be left untouched and copied.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a>[]<br />A new array.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Transform">Transform Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />