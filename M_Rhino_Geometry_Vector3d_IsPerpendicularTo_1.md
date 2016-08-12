# Vector3d.IsPerpendicularTo Method (Vector3d, Double)
 

Determines whether this vector is perpendicular to another vector, within a provided angle tolerance.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool IsPerpendicularTo(
	Vector3d other,
	double angleTolerance
)
```

**VB**<br />
``` VB
Public Function IsPerpendicularTo ( 
	other As Vector3d,
	angleTolerance As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Vector to use for comparison.</dd><dt>angleTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Angle tolerance (in radians).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if vectors form Pi-radians (90-degree) angles with each other; otherwise false.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3d">Vector3d Structure</a><br /><a href="Overload_Rhino_Geometry_Vector3d_IsPerpendicularTo">IsPerpendicularTo Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />