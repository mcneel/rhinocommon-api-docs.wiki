# Cone.AngleInRadians Method 
 

Computes the angle (in radians) between the axis and the side of the cone. The angle and the height have the same sign.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public double AngleInRadians()
```

**VB**<br />
``` VB
Public Function AngleInRadians As Double
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />Math.Atan(Radius / Height) if the height is not 0; 0 if the radius is 0; Math.PI otherwise.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Cone">Cone Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />