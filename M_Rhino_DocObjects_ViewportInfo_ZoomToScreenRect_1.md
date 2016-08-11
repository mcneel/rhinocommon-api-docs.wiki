# ViewportInfo.ZoomToScreenRect Method (Int32, Int32, Int32, Int32)
 

Zooms to a screen zone. 
View changing from screen input points. Handy for using a mouse to manipulate a view. ZoomToScreenRect() may change camera and frustum settings.


**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool ZoomToScreenRect(
	int left,
	int top,
	int right,
	int bottom
)
```

**VB**<br />
``` VB
Public Function ZoomToScreenRect ( 
	left As Integer,
	top As Integer,
	right As Integer,
	bottom As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>left</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Screen coord.</dd><dt>top</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Screen coord.</dd><dt>right</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Screen coord.</dd><dt>bottom</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Screen coord.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the operation succeeded; otherwise, false.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ViewportInfo">ViewportInfo Class</a><br /><a href="Overload_Rhino_DocObjects_ViewportInfo_ZoomToScreenRect">ZoomToScreenRect Overload</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />