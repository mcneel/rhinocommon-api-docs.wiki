# OptionDouble Constructor (Double, Boolean, Double)
 

Initializes a new instance of the double option class.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public OptionDouble(
	double initialValue,
	bool setLowerLimit,
	double limit
)
```

**VB**<br />
``` VB
Public Sub New ( 
	initialValue As Double,
	setLowerLimit As Boolean,
	limit As Double
)
```


#### Parameters
&nbsp;<dl><dt>initialValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The initial number .</dd><dt>setLowerLimit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, limit sets the lower limit and upper limit is undefined. If false, limit sets the upper limit and lower limit is undefined.</dd><dt>limit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The lower limit if setLowerLimit is true; otherwise, the upper limit.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_OptionDouble">OptionDouble Class</a><br /><a href="Overload_Rhino_Input_Custom_OptionDouble__ctor">OptionDouble Overload</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />