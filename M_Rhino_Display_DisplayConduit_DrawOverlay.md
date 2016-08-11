# DisplayConduit.DrawOverlay Method 
 

If Rhino is in a feedback mode, the draw overlay call allows for temporary geometry to be drawn on top of everything in the scene. This is similar to the dynamic draw routine that occurs with custom get point. 
The default implementation does nothing.


**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void DrawOverlay(
	DrawEventArgs e
)
```

**VB**<br />
``` VB
Protected Overridable Sub DrawOverlay ( 
	e As DrawEventArgs
)
```


#### Parameters
&nbsp;<dl><dt>e</dt><dd>Type: <a href="T_Rhino_Display_DrawEventArgs">Rhino.Display.DrawEventArgs</a><br />The event argument contains the current viewport and display state.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayConduit">DisplayConduit Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />