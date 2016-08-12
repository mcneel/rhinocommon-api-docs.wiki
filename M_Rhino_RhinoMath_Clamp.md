# RhinoMath.Clamp Method (Double, Double, Double)
 

Restricts a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> to be specified within an interval of two numbers.

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static double Clamp(
	double value,
	double bound1,
	double bound2
)
```

**VB**<br />
``` VB
Public Shared Function Clamp ( 
	value As Double,
	bound1 As Double,
	bound2 As Double
) As Double
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A number.</dd><dt>bound1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A first bound.</dd><dt>bound2</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A second bound. This does not necessarily need to be larger or smaller than bound1.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The clamped value.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_RhinoMath">RhinoMath Class</a><br /><a href="Overload_Rhino_RhinoMath_Clamp">Clamp Overload</a><br /><a href="N_Rhino">Rhino Namespace</a><br />