# Light.GetAttenuation Method 
 

Gets the attenuation settings (ignored for "directional" and "ambient" lights). 
attenuation = 1/(a0 + d*a1 + d^2*a2) where d = distance to light.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public double GetAttenuation(
	double d
)
```

**VB**<br />
``` VB
Public Function GetAttenuation ( 
	d As Double
) As Double
```


#### Parameters
&nbsp;<dl><dt>d</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The distance to evaluate.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />0 if a0 + d*a1 + d^2*a2 <= 0.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Light">Light Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />