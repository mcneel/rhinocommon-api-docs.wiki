# GetInteger.SetUpperLimit Method 
 

Sets an upper limit on the number that can be returned. By default there is no upper limit.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void SetUpperLimit(
	int upperLimit,
	bool strictlyLessThan
)
```

**VB**<br />
``` VB
Public Sub SetUpperLimit ( 
	upperLimit As Integer,
	strictlyLessThan As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>upperLimit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />largest acceptable number.</dd><dt>strictlyLessThan</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then the returned number will be < upper_limit.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetInteger">GetInteger Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />