# GetInteger.SetLowerLimit Method 
 

Sets a lower limit on the number that can be returned. By default there is no lower limit.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void SetLowerLimit(
	int lowerLimit,
	bool strictlyGreaterThan
)
```

**VB**<br />
``` VB
Public Sub SetLowerLimit ( 
	lowerLimit As Integer,
	strictlyGreaterThan As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>lowerLimit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />smallest acceptable number.</dd><dt>strictlyGreaterThan</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then the returned number will be > lower_limit.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetInteger">GetInteger Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />