# DisplayConduit.CalculateBoundingBoxZoomExtents Method 
 

If you want to participate in the Zoom Extents command with your display conduit, then you will need to override ZoomExtentsBoundingBox. Typically you could just call your CalculateBoundingBox override, but you may also want to spend a little more time here and compute a tighter bounding box for your conduit geometry if that is needed. 
The default implementation does nothing.


**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void CalculateBoundingBoxZoomExtents(
	CalculateBoundingBoxEventArgs e
)
```

**VB**<br />
``` VB
Protected Overridable Sub CalculateBoundingBoxZoomExtents ( 
	e As CalculateBoundingBoxEventArgs
)
```


#### Parameters
&nbsp;<dl><dt>e</dt><dd>Type: <a href="T_Rhino_Display_CalculateBoundingBoxEventArgs">Rhino.Display.CalculateBoundingBoxEventArgs</a><br />The event argument contain the current bounding box state.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayConduit">DisplayConduit Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />