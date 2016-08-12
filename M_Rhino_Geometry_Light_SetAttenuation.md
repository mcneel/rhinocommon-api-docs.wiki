# Light.SetAttenuation Method 
 

Sets the attenuation settings (ignored for "directional" and "ambient" lights). 
attenuation = 1/(a0 + d*a1 + d^2*a2) where d = distance to light.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void SetAttenuation(
	double a0,
	double a1,
	double a2
)
```

**VB**<br />
``` VB
Public Sub SetAttenuation ( 
	a0 As Double,
	a1 As Double,
	a2 As Double
)
```


#### Parameters
&nbsp;<dl><dt>a0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The new constant attenuation divisor term.</dd><dt>a1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The new reverse linear attenuation divisor term.</dd><dt>a2</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The new reverse quadratic attenuation divisor term.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Light">Light Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />