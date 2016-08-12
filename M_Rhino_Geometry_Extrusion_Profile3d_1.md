# Extrusion.Profile3d Method (Int32, Double)
 

Gets a transversal isocurve of the extruded profile.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Curve Profile3d(
	int profileIndex,
	double s
)
```

**VB**<br />
``` VB
Public Function Profile3d ( 
	profileIndex As Integer,
	s As Double
) As Curve
```


#### Parameters
&nbsp;<dl><dt>profileIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />0 <= profileIndex < ProfileCount The outer profile has index 0.</dd><dt>s</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />0.0 <= s <= 1.0 A relative parameter controling which profile is returned. 0 = bottom profile and 1 = top profile.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />The profile.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Extrusion">Extrusion Class</a><br /><a href="Overload_Rhino_Geometry_Extrusion_Profile3d">Profile3d Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />