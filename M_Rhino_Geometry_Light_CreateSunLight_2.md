# Light.CreateSunLight Method (Double, Double, Double)
 

Constructs a light that represents the Sun.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Light CreateSunLight(
	double northAngleDegrees,
	double azimuthDegrees,
	double altitudeDegrees
)
```

**VB**<br />
``` VB
Public Shared Function CreateSunLight ( 
	northAngleDegrees As Double,
	azimuthDegrees As Double,
	altitudeDegrees As Double
) As Light
```


#### Parameters
&nbsp;<dl><dt>northAngleDegrees</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The angle of North in degrees. North is the angle between positive World Y axis and model North, as measured on World XY plane.</dd><dt>azimuthDegrees</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The Azimuth angle value in degrees. Azimuth is the compass angle from North.</dd><dt>altitudeDegrees</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The Altitude angle in degrees. Altitude is the angle above the ground plane.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Light">Light</a><br />A new sun light.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_Rhino_Runtime_RdkNotLoadedException">RdkNotLoadedException</a></td><td>If the RDK is not loaded.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Light">Light Class</a><br /><a href="Overload_Rhino_Geometry_Light_CreateSunLight">CreateSunLight Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />