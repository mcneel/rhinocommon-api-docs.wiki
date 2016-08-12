# RhinoMath.UnitScale Method 
 

Computes the scale factor for changing the measurements unit systems.

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static double UnitScale(
	UnitSystem from,
	UnitSystem to
)
```

**VB**<br />
``` VB
Public Shared Function UnitScale ( 
	from As UnitSystem,
	to As UnitSystem
) As Double
```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: <a href="T_Rhino_UnitSystem">Rhino.UnitSystem</a><br />The system to convert from.</dd><dt>to</dt><dd>Type: <a href="T_Rhino_UnitSystem">Rhino.UnitSystem</a><br />The system to convert measurements into.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />A scale multiplier.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_RhinoMath">RhinoMath Class</a><br /><a href="N_Rhino">Rhino Namespace</a><br />