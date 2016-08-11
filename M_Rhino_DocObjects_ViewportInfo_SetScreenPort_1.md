# ViewportInfo.SetScreenPort Method (Rectangle, Int32, Int32)
 

Gets the location of viewport in pixels. 
See value meanings in <a href="M_Rhino_DocObjects_ViewportInfo_SetScreenPort_2">SetScreenPort</a>.


**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool SetScreenPort(
	Rectangle windowRectangle,
	int near,
	int far
)
```

**VB**<br />
``` VB
Public Function SetScreenPort ( 
	windowRectangle As Rectangle,
	near As Integer,
	far As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>windowRectangle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">System.Drawing.Rectangle</a><br />A new rectangle.</dd><dt>near</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The near value.</dd><dt>far</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The far value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if input is valid.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ViewportInfo">ViewportInfo Class</a><br /><a href="Overload_Rhino_DocObjects_ViewportInfo_SetScreenPort">SetScreenPort Overload</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />