# RhinoPageView.ActiveViewport Property 
 

The ActiveViewport is the same as the MainViewport for standard RhinoViews. In a RhinoPageView, the active viewport may be the RhinoViewport of a child detail object. Most of the time, you will use ActiveViewport unless you explicitly need to work with the main viewport.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public override RhinoViewport ActiveViewport { get; }
```

**VB**<br />
``` VB
Public Overrides ReadOnly Property ActiveViewport As RhinoViewport
	Get
```


#### Property Value
Type: <a href="T_Rhino_Display_RhinoViewport">RhinoViewport</a>

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoPageView">RhinoPageView Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />