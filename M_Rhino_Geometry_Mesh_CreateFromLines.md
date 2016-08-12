# Mesh.CreateFromLines Method 
 

Creates a mesh by analizing the edge structure that could result from the extraction of edges from an original mesh.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Mesh CreateFromLines(
	Curve[] lines,
	int maxFaceValence,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromLines ( 
	lines As Curve(),
	maxFaceValence As Integer,
	tolerance As Double
) As Mesh
```


#### Parameters
&nbsp;<dl><dt>lines</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a>[]<br />Lines to use for computation.</dd><dt>maxFaceValence</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The maximum valence for faces to be probed.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The distance after which two end points of lines are considered coincident.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Mesh">Mesh</a><br />A new mesh, or null if no mesh is constructed.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />