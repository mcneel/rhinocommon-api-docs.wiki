# Sphere.NormalAt Method 
 

Computes the normal at a specific angular location on the sphere.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Vector3d NormalAt(
	double longitudeRadians,
	double latitudeRadians
)
```

**VB**<br />
``` VB
Public Function NormalAt ( 
	longitudeRadians As Double,
	latitudeRadians As Double
) As Vector3d
```


#### Parameters
&nbsp;<dl><dt>longitudeRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A number within the interval [0, 2pi].</dd><dt>latitudeRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A number within the interval [-pi/2, pi/2].</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3d">Vector3d</a><br />A vector.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Sphere">Sphere Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />