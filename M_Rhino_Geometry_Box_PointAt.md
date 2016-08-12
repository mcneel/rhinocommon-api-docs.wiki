# Box.PointAt Method 
 

Evaluates the box volume at the given unitized parameters. 
The box has idealized side length of 1x1x1.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point3d PointAt(
	double x,
	double y,
	double z
)
```

**VB**<br />
``` VB
Public Function PointAt ( 
	x As Double,
	y As Double,
	z As Double
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>x</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Unitized parameter (between 0 and 1 is inside the box) along box X direction.</dd><dt>y</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Unitized parameter (between 0 and 1 is inside the box) along box Y direction.</dd><dt>z</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Unitized parameter (between 0 and 1 is inside the box) along box Z direction.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />The point at (x,y,z).

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Box">Box Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />