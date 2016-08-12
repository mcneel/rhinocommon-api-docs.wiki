# RhinoMath.IsValidDouble Method 
 

Determines whether a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> value is valid within the RhinoCommon context. 
Rhino does not use Double.NaN by convention, so this test evaluates to true if:

x is not equal to RhinoMath.UnsetValue

System.Double.IsNaN(x) evaluates to false

System.Double.IsInfinity(x) evaluates to false


**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool IsValidDouble(
	double x
)
```

**VB**<br />
``` VB
Public Shared Function IsValidDouble ( 
	x As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>x</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br /><a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> number to test for validity.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the number if valid, false if the number is NaN, Infinity or Unset.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_RhinoMath">RhinoMath Class</a><br /><a href="N_Rhino">Rhino Namespace</a><br />