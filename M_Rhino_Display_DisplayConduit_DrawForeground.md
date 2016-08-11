# DisplayConduit.DrawForeground Method 
 

Called after all non-highlighted objects have been drawn and PostDrawObjects has been called. Depth writing and testing are turned OFF. If you want to draw with depth writing/testing, see PostDrawObjects. 
The default implementation does nothing.


**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void DrawForeground(
	DrawEventArgs e
)
```

**VB**<br />
``` VB
Protected Overridable Sub DrawForeground ( 
	e As DrawEventArgs
)
```


#### Parameters
&nbsp;<dl><dt>e</dt><dd>Type: <a href="T_Rhino_Display_DrawEventArgs">Rhino.Display.DrawEventArgs</a><br />The event argument contains the current viewport and display state.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayConduit">DisplayConduit Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />