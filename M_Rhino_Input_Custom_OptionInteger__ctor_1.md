# OptionInteger Constructor (Int32, Boolean, Int32)
 

Initializes a new instance of the <a href="T_Rhino_Input_Custom_OptionInteger">OptionInteger</a> class.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public OptionInteger(
	int initialValue,
	bool setLowerLimit,
	int limit
)
```

**VB**<br />
``` VB
Public Sub New ( 
	initialValue As Integer,
	setLowerLimit As Boolean,
	limit As Integer
)
```


#### Parameters
&nbsp;<dl><dt>initialValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The initial value.</dd><dt>setLowerLimit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, limit sets the lower limit and upper limit is undefined If false, limit sets the upper limit and lower limit is undefined.</dd><dt>limit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />If `setLowerLimit` is true, then `limit` is the minimum value. Otherwise, it is the maximum.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_OptionInteger">OptionInteger Class</a><br /><a href="Overload_Rhino_Input_Custom_OptionInteger__ctor">OptionInteger Overload</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />