# StatusBar.ShowProgressMeter Method 
 

Starts, or shows, Rhino's status bar progress meter.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static int ShowProgressMeter(
	int lowerLimit,
	int upperLimit,
	string label,
	bool embedLabel,
	bool showPercentComplete
)
```

**VB**<br />
``` VB
Public Shared Function ShowProgressMeter ( 
	lowerLimit As Integer,
	upperLimit As Integer,
	label As String,
	embedLabel As Boolean,
	showPercentComplete As Boolean
) As Integer
```


#### Parameters
&nbsp;<dl><dt>lowerLimit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The lower limit of the progress meter's range.</dd><dt>upperLimit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The upper limit of the progress meter's range.</dd><dt>label</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The short description of the progress (e.g. "Calculating", "Meshing", etc)</dd><dt>embedLabel</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then the label will be embeded in the progress meter. If false, then the label will appear to the left of the progress meter.</dd><dt>showPercentComplete</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then the percent complete will appear in the progress meter.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />1 - The progress meter was created successfully. 0 - The progress meter was not created. -1 - The progress meter was not created because some other process has already created it.

## See Also


#### Reference
<a href="T_Rhino_UI_StatusBar">StatusBar Class</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />