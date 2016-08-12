# HiddenLineDrawingSegment.CurveSideFills Property 
 

The SideFill fields are only valid for visible curves. With respect to the HiddenLineDrawing, the region to the left (or right respecively) of this curve is described by CurveSideFills[0] or CurveSideFills[1], respectively. If exactly one of these regions is empty this is a scene silhouette. If this region conains a surface it is either a surface which in 3-D is adjacent to this edge or it an surface that is further away from the camera, we call this a shadow surface. unknown is used for unset values and for projecting curves

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public HiddenLineDrawingSegment.SideFill[] CurveSideFills { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property CurveSideFills As HiddenLineDrawingSegment.SideFill()
	Get
```


#### Property Value
Type: <a href="T_Rhino_Geometry_HiddenLineDrawingSegment_SideFill">HiddenLineDrawingSegment.SideFill</a>[]

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_HiddenLineDrawingSegment">HiddenLineDrawingSegment Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />