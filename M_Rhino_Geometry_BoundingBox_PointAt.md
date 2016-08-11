# BoundingBox.PointAt Method 
 

Evaluates the boundingbox with normalized parameters. 
The box has idealized side length of 1x1x1.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Point3d PointAt(
	double tx,
	double ty,
	double tz
)
```

**VB**<br />
``` VB
Public Function PointAt ( 
	tx As Double,
	ty As Double,
	tz As Double
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>tx</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Normalized (between 0 and 1 is inside the box) parameter along the X direction.</dd><dt>ty</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Normalized (between 0 and 1 is inside the box) parameter along the Y direction.</dd><dt>tz</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Normalized (between 0 and 1 is inside the box) parameter along the Z direction.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />The point at the {tx, ty, tz} parameters.

## See Also


#### Reference
<a href="T_Rhino_Geometry_BoundingBox">BoundingBox Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />