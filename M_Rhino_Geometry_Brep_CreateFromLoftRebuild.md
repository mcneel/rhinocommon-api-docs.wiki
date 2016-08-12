# Brep.CreateFromLoftRebuild Method 
 

Constructs one or more Breps by lofting through a set of curves. Input for the loft is simplified by rebuilding to a specified number of control points.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Brep[] CreateFromLoftRebuild(
	IEnumerable<Curve> curves,
	Point3d start,
	Point3d end,
	LoftType loftType,
	bool closed,
	int rebuildPointCount
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromLoftRebuild ( 
	curves As IEnumerable(Of Curve),
	start As Point3d,
	end As Point3d,
	loftType As LoftType,
	closed As Boolean,
	rebuildPointCount As Integer
) As Brep()
```


#### Parameters
&nbsp;<dl><dt>curves</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Curve">Curve</a>)<br />The curves to loft through. This function will not perform any curve sorting. You must pass in curves in the order you want them lofted. This function will not adjust the directions of open curves. Use Curve.DoDirectionsMatch and Curve.Reverse to adjust the directions of open curves. This function will not adjust the seams of closed curves. Use Curve.ChangeClosedCurveSeam to adjust the seam of closed curves.</dd><dt>start</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Optional starting point of loft. Use Point3d.Unset if you do not want to include a start point.</dd><dt>end</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Optional ending point of lost. Use Point3d.Unset if you do not want to include an end point.</dd><dt>loftType</dt><dd>Type: <a href="T_Rhino_Geometry_LoftType">Rhino.Geometry.LoftType</a><br />type of loft to perform.</dd><dt>closed</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the last curve in this loft should be connected back to the first one.</dd><dt>rebuildPointCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A number of points to use while rebuilding the curves. 0 leaves turns this parameter off.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a>[]<br />Constructs a closed surface, continuing the surface past the last curve around to the first curve. Available when you have selected three shape curves.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />