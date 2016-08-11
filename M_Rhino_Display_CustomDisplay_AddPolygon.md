# CustomDisplay.AddPolygon Method 
 

Adds a polygon to the drawing list. Polygons are not like Hatches, when you supply a concave polygon, the shading probably won't work.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void AddPolygon(
	IEnumerable<Point3d> polygon,
	Color fillColor,
	Color edgeColor,
	bool drawFill,
	bool drawEdge
)
```

**VB**<br />
``` VB
Public Sub AddPolygon ( 
	polygon As IEnumerable(Of Point3d),
	fillColor As Color,
	edgeColor As Color,
	drawFill As Boolean,
	drawEdge As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>polygon</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />Points that define the corners of the polygon.</dd><dt>fillColor</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Fill color of polygon.</dd><dt>edgeColor</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Edge color of polygon.</dd><dt>drawFill</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the polygon contents will be drawn.</dd><dt>drawEdge</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the polygon edge will be drawn.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_CustomDisplay">CustomDisplay Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />