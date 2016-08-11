# StatusBar.UpdateProgressMeter Method 
 

Sets the current position of Rhino's status bar progress meter.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static int UpdateProgressMeter(
	int position,
	bool absolute
)
```

**VB**<br />
``` VB
Public Shared Function UpdateProgressMeter ( 
	position As Integer,
	absolute As Boolean
) As Integer
```


#### Parameters
&nbsp;<dl><dt>position</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The new value. This can be stated in absolute terms, or relative compared to the current position. 
The interval bounds are specified when you first show the bar using <a href="M_Rhino_UI_StatusBar_ShowProgressMeter">ShowProgressMeter(Int32, Int32, String, Boolean, Boolean)</a>.</dd><dt>absolute</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then the progress meter is moved to position. If false, then the progress meter is moved position from the current position (relative).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The previous position if successful.

## See Also


#### Reference
<a href="T_Rhino_UI_StatusBar">StatusBar Class</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />