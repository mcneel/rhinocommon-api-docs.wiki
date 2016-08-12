# NurbsSurface.CreateThroughPoints Method 
 

Constructs a NURBS surface from a 2D grid of points.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static NurbsSurface CreateThroughPoints(
	IEnumerable<Point3d> points,
	int uCount,
	int vCount,
	int uDegree,
	int vDegree,
	bool uClosed,
	bool vClosed
)
```

**VB**<br />
``` VB
Public Shared Function CreateThroughPoints ( 
	points As IEnumerable(Of Point3d),
	uCount As Integer,
	vCount As Integer,
	uDegree As Integer,
	vDegree As Integer,
	uClosed As Boolean,
	vClosed As Boolean
) As NurbsSurface
```


#### Parameters
&nbsp;<dl><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />Control point locations.</dd><dt>uCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of points in U direction.</dd><dt>vCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of points in V direction.</dd><dt>uDegree</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Degree of surface in U direction.</dd><dt>vDegree</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Degree of surface in V direction.</dd><dt>uClosed</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the surface should be closed in the U direction.</dd><dt>vClosed</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the surface should be closed in the V direction.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_NurbsSurface">NurbsSurface</a><br />A NurbsSurface on success or null on failure.

## Remarks
uCount multiplied by vCount must equal the number of points supplied.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_NurbsSurface">NurbsSurface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />