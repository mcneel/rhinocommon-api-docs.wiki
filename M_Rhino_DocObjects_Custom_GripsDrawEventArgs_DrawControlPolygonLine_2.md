# GripsDrawEventArgs.DrawControlPolygonLine Method (Point3d, Point3d, Int32, Int32)
 

Draws the lines in a control polygons. 
This is an helper function.


**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void DrawControlPolygonLine(
	Point3d start,
	Point3d end,
	int startStatus,
	int endStatus
)
```

**VB**<br />
``` VB
Public Sub DrawControlPolygonLine ( 
	start As Point3d,
	end As Point3d,
	startStatus As Integer,
	endStatus As Integer
)
```


#### Parameters
&nbsp;<dl><dt>start</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The point start.</dd><dt>end</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The point end.</dd><dt>startStatus</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of Grip status at start of line defined by start and end.</dd><dt>endStatus</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index if Grip status at end of line defined by start and end.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Custom_GripsDrawEventArgs">GripsDrawEventArgs Class</a><br /><a href="Overload_Rhino_DocObjects_Custom_GripsDrawEventArgs_DrawControlPolygonLine">DrawControlPolygonLine Overload</a><br /><a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom Namespace</a><br />