# Extrusion.GetProfilePlane Method 
 

Gets the 3D plane containing the profile curve at a normalized path parameter.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Plane GetProfilePlane(
	double s
)
```

**VB**<br />
``` VB
Public Function GetProfilePlane ( 
	s As Double
) As Plane
```


#### Parameters
&nbsp;<dl><dt>s</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />0.0 = starting profile 1.0 = ending profile.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Plane">Plane</a><br />A plane. The plane is Invalid on failure.

## Remarks
When no mitering is happening, GetPathPlane() and GetProfilePlane() return the same plane.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Extrusion">Extrusion Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />