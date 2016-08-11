# RhinoViewport.GetScreenPort Method 
 

Location of viewport in pixels. These are provided so you can set the port you are using and get the appropriate transformations to and from screen space.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool GetScreenPort(
	out int portLeft,
	out int portRight,
	out int portBottom,
	out int portTop,
	out int portNear,
	out int portFar
)
```

**VB**<br />
``` VB
Public Function GetScreenPort ( 
	<OutAttribute> ByRef portLeft As Integer,
	<OutAttribute> ByRef portRight As Integer,
	<OutAttribute> ByRef portBottom As Integer,
	<OutAttribute> ByRef portTop As Integer,
	<OutAttribute> ByRef portNear As Integer,
	<OutAttribute> ByRef portFar As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>portLeft</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />portLeft != portRight.</dd><dt>portRight</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />portLeft != portRight.</dd><dt>portBottom</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />portTop != portBottom.</dd><dt>portTop</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />portTop != portBottom.</dd><dt>portNear</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The viewport near value.</dd><dt>portFar</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The viewport far value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the operation is successful.

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoViewport">RhinoViewport Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />