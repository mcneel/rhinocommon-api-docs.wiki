# Mesh.CreateFromCurvePipe Method 
 

Constructs a new mesh pipe from a curve.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Mesh CreateFromCurvePipe(
	Curve curve,
	double radius,
	int segments,
	int accuracy,
	MeshPipeCapStyle capType,
	bool faceted,
	IEnumerable<Interval> intervals = null
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromCurvePipe ( 
	curve As Curve,
	radius As Double,
	segments As Integer,
	accuracy As Integer,
	capType As MeshPipeCapStyle,
	faceted As Boolean,
	Optional intervals As IEnumerable(Of Interval) = Nothing
) As Mesh
```


#### Parameters
&nbsp;<dl><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />A curve to pipe.</dd><dt>radius</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The radius of the pipe.</dd><dt>segments</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of segments in the pipe.</dd><dt>accuracy</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The accuracy of the pipe.</dd><dt>capType</dt><dd>Type: <a href="T_Rhino_Geometry_MeshPipeCapStyle">Rhino.Geometry.MeshPipeCapStyle</a><br />The type of cap to be created at the end of the pipe.</dd><dt>faceted</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Specifies whether the pipe is faceted, or not.</dd><dt>intervals (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Interval">Interval</a>)<br />A series of intervals to pipe. This value can be null.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Mesh">Mesh</a><br />A new mesh, or null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />