# Curve.Rebuild Method 
 

Rebuild a curve with a specific point count.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public NurbsCurve Rebuild(
	int pointCount,
	int degree,
	bool preserveTangents
)
```

**VB**<br />
``` VB
Public Function Rebuild ( 
	pointCount As Integer,
	degree As Integer,
	preserveTangents As Boolean
) As NurbsCurve
```


#### Parameters
&nbsp;<dl><dt>pointCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of control points in the rebuild curve.</dd><dt>degree</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Degree of curve. Valid values are between and including 1 and 11.</dd><dt>preserveTangents</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the end tangents of the input curve will be preserved.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_NurbsCurve">NurbsCurve</a><br />A Nurbs curve on success or null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />