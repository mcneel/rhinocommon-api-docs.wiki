# CustomObjectGrips.OnDraw Method 
 

Draws the grips. In your implementation, override this if you need to draw dynamic elements and then call this base implementation to draw the grips themselves.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void OnDraw(
	GripsDrawEventArgs args
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnDraw ( 
	args As GripsDrawEventArgs
)
```


#### Parameters
&nbsp;<dl><dt>args</dt><dd>Type: <a href="T_Rhino_DocObjects_Custom_GripsDrawEventArgs">Rhino.DocObjects.Custom.GripsDrawEventArgs</a><br />The grips draw event arguments.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Custom_CustomObjectGrips">CustomObjectGrips Class</a><br /><a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom Namespace</a><br />