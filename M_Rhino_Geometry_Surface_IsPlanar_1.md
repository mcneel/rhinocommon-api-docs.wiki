# Surface.IsPlanar Method (Double)
 

Tests a surface to see if it is planar to a given tolerance.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool IsPlanar(
	double tolerance
)
```

**VB**<br />
``` VB
Public Function IsPlanar ( 
	tolerance As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />tolerance to use when checking.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if there is a plane such that the maximum distance from the surface to the plane is <= tolerance.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="Overload_Rhino_Geometry_Surface_IsPlanar">IsPlanar Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />