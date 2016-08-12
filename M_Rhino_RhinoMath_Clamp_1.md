# RhinoMath.Clamp Method (Int32, Int32, Int32)
 

Restricts a <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> to be specified within an interval of two integers.

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static int Clamp(
	int value,
	int bound1,
	int bound2
)
```

**VB**<br />
``` VB
Public Shared Function Clamp ( 
	value As Integer,
	bound1 As Integer,
	bound2 As Integer
) As Integer
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />An integer.</dd><dt>bound1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A first bound.</dd><dt>bound2</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A second bound. This does not necessarily need to be larger or smaller than bound1.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The clamped value.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_RhinoMath">RhinoMath Class</a><br /><a href="Overload_Rhino_RhinoMath_Clamp">Clamp Overload</a><br /><a href="N_Rhino">Rhino Namespace</a><br />