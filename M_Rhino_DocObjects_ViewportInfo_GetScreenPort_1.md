# ViewportInfo.GetScreenPort Method (Int32, Int32)
 

Gets the location of viewport in pixels. 
See value meanings in <a href="M_Rhino_DocObjects_ViewportInfo_SetScreenPort_2">SetScreenPort</a>.


**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Rectangle GetScreenPort(
	out int near,
	out int far
)
```

**VB**<br />
``` VB
Public Function GetScreenPort ( 
	<OutAttribute> ByRef near As Integer,
	<OutAttribute> ByRef far As Integer
) As Rectangle
```


#### Parameters
&nbsp;<dl><dt>near</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The near value. This out parameter is assigned during the call.</dd><dt>far</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The far value. This out parameter is assigned during the call.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a><br />The rectangle, or <a href="http://msdn2.microsoft.com/en-us/library/88t81912" target="_blank">Empty</a> rectangle on error.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ViewportInfo">ViewportInfo Class</a><br /><a href="Overload_Rhino_DocObjects_ViewportInfo_GetScreenPort">GetScreenPort Overload</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />