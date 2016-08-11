# ViewportInfo.SetScreenPort Method (Int32, Int32, Int32, Int32, Int32, Int32)
 

Location of viewport in pixels. These are provided so you can set the port you are using and get the appropriate transformations to and from screen space. // For a Windows window / int width = width of window client area in pixels; / int height = height of window client area in pixels; / port_left = 0; / port_right = width; / port_top = 0; / port_bottom = height; / port_near = 0; / port_far = 1; / SetScreenPort( port_left, port_right, / port_bottom, port_top, / port_near, port_far );

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool SetScreenPort(
	int left,
	int right,
	int bottom,
	int top,
	int near,
	int far
)
```

**VB**<br />
``` VB
Public Function SetScreenPort ( 
	left As Integer,
	right As Integer,
	bottom As Integer,
	top As Integer,
	near As Integer,
	far As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>left</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A left value.</dd><dt>right</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A left value. (port_left != port_right)</dd><dt>bottom</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A bottom value.</dd><dt>top</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A top value. (port_top != port_bottom)</dd><dt>near</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A near value.</dd><dt>far</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A far value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if input is valid.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ViewportInfo">ViewportInfo Class</a><br /><a href="Overload_Rhino_DocObjects_ViewportInfo_SetScreenPort">SetScreenPort Overload</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />