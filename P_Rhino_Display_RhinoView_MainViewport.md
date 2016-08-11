# RhinoView.MainViewport Property 
 

A RhinoView contains a "main viewport" that fills the entire view client window. RhinoPageViews may also contain nested child RhinoViewports for implementing detail viewports. The MainViewport will always return this RhinoView's m_vp.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoViewport MainViewport { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property MainViewport As RhinoViewport
	Get
```


#### Property Value
Type: <a href="T_Rhino_Display_RhinoViewport">RhinoViewport</a>

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoView">RhinoView Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />