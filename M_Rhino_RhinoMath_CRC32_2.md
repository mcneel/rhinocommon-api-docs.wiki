# RhinoMath.CRC32 Method (UInt32, Int32)
 

Advances the cyclic redundancy check value remainder given a <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>. http://en.wikipedia.org/wiki/Cyclic_redundancy_check.

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static uint CRC32(
	uint currentRemainder,
	int value
)
```

**VB**<br />
``` VB
Public Shared Function CRC32 ( 
	currentRemainder As UInteger,
	value As Integer
) As UInteger
```


#### Parameters
&nbsp;<dl><dt>currentRemainder</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The remainder from which to start.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The value to add to the current remainder.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a><br />The new current remainder.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_RhinoMath">RhinoMath Class</a><br /><a href="Overload_Rhino_RhinoMath_CRC32">CRC32 Overload</a><br /><a href="N_Rhino">Rhino Namespace</a><br />