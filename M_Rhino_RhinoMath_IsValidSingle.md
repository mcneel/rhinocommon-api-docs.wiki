# RhinoMath.IsValidSingle Method 
 

Determines whether a <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a> value is valid within the RhinoCommon context. 
Rhino does not use Single.NaN by convention, so this test evaluates to true if:

x is not equal to RhinoMath.UnsetValue,

System.Single.IsNaN(x) evaluates to false

System.Single.IsInfinity(x) evaluates to false


**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool IsValidSingle(
	float x
)
```

**VB**<br />
``` VB
Public Shared Function IsValidSingle ( 
	x As Single
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>x</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br /><a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a> number to test for validity.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the number if valid, false if the number is NaN, Infinity or Unset.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_RhinoMath">RhinoMath Class</a><br /><a href="N_Rhino">Rhino Namespace</a><br />