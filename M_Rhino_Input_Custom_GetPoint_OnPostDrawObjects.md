# GetPoint.OnPostDrawObjects Method 
 

In the "rare" case that you need to draw some depth buffered geometry during a GetPoint operation, override the OnPostDrawObjects function. NOTE!! Overriding this function comes with a significant performance penalty because the scene needs to be fully regenerated every frame where the standard DynamicDraw event draws temporary decorations (geometry) on top of a static scene.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void OnPostDrawObjects(
	DrawEventArgs e
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnPostDrawObjects ( 
	e As DrawEventArgs
)
```


#### Parameters
&nbsp;<dl><dt>e</dt><dd>Type: <a href="T_Rhino_Display_DrawEventArgs">Rhino.Display.DrawEventArgs</a><br />Current argument for the event.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetPoint">GetPoint Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />