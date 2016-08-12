# Unroller.AddFollowingGeometry Method (IEnumerable(Point3d), IEnumerable(String))
 

Adds text dots that should be unrolled along with the surface/brep.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void AddFollowingGeometry(
	IEnumerable<Point3d> dotLocations,
	IEnumerable<string> dotText
)
```

**VB**<br />
``` VB
Public Sub AddFollowingGeometry ( 
	dotLocations As IEnumerable(Of Point3d),
	dotText As IEnumerable(Of String)
)
```


#### Parameters
&nbsp;<dl><dt>dotLocations</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />An array, a list, or any enumerable set of dot locations.</dd><dt>dotText</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />An array, a list, or any enumerable set of dot strings.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Unroller">Unroller Class</a><br /><a href="Overload_Rhino_Geometry_Unroller_AddFollowingGeometry">AddFollowingGeometry Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />