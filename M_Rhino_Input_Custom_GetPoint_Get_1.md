# GetPoint.Get Method (Boolean)
 

After setting up options and so on, call this method to get a 3d point.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public GetResult Get(
	bool onMouseUp
)
```

**VB**<br />
``` VB
Public Function Get ( 
	onMouseUp As Boolean
) As GetResult
```


#### Parameters
&nbsp;<dl><dt>onMouseUp</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If false, the point is returned when the left mouse button goes down. If true, the point is returned when the left mouse button goes up.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Input_GetResult">GetResult</a><br /><a href="T_Rhino_Input_GetResult">Point</a> if the user chose a point; other enumeration value otherwise.

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetPoint">GetPoint Class</a><br /><a href="Overload_Rhino_Input_Custom_GetPoint_Get">Get Overload</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />