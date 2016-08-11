# PickContext.View Property 
 

This view can be a model view or a page view. When view is a page view, then you need to distingish between the viewports MainViewport() and ActiveViewport(). When m_view is a model view, both MainViewport() and ActiveViewport() return the world view's viewport.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoView View { get; set; }
```

**VB**<br />
``` VB
Public Property View As RhinoView
	Get
	Set
```


#### Property Value
Type: <a href="T_Rhino_Display_RhinoView">RhinoView</a>

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_PickContext">PickContext Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />