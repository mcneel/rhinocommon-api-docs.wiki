# Light.CreateSunLight Method (Double, DateTime, Double, Double)
 

Constructs a light which simulates the Sun based on a given time and location on Earth.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Light CreateSunLight(
	double northAngleDegrees,
	DateTime when,
	double latitudeDegrees,
	double longitudeDegrees
)
```

**VB**<br />
``` VB
Public Shared Function CreateSunLight ( 
	northAngleDegrees As Double,
	when As DateTime,
	latitudeDegrees As Double,
	longitudeDegrees As Double
) As Light
```


#### Parameters
&nbsp;<dl><dt>northAngleDegrees</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The angle of North in degrees. North is the angle between positive World Y axis and model North, as measured on World XY plane.</dd><dt>when</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">System.DateTime</a><br />The time of the measurement. The Kind property of DateTime specifies whether this is in local or universal time. 
Local and Undefined <a href="http://msdn2.microsoft.com/en-us/library/shx7s921" target="_blank">daytime kinds</a> in this argument are considered local.</dd><dt>latitudeDegrees</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The latitude, in degrees, of the location on Earth.</dd><dt>longitudeDegrees</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The longitude, in degrees, of the location on Earth.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Light">Light</a><br />A newly constructed light object.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_Rhino_Runtime_RdkNotLoadedException">RdkNotLoadedException</a></td><td>If the RDK is not loaded.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Light">Light Class</a><br /><a href="Overload_Rhino_Geometry_Light_CreateSunLight">CreateSunLight Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />