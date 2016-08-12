# Curve.DoDirectionsMatch Method 
 

Determines whether two curves travel more or less in the same direction.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool DoDirectionsMatch(
	Curve curveA,
	Curve curveB
)
```

**VB**<br />
``` VB
Public Shared Function DoDirectionsMatch ( 
	curveA As Curve,
	curveB As Curve
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>curveA</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />First curve to test.</dd><dt>curveB</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Second curve to test.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if both curves more or less point in the same direction, false if they point in the opposite directions.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />