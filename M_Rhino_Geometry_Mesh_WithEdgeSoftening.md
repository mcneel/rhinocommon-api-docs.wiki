# Mesh.WithEdgeSoftening Method 
 

Constructs new mesh from the current one, with edge softening applied to it.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Mesh WithEdgeSoftening(
	double softeningRadius,
	bool chamfer,
	bool faceted,
	bool force,
	double angleThreshold
)
```

**VB**<br />
``` VB
Public Function WithEdgeSoftening ( 
	softeningRadius As Double,
	chamfer As Boolean,
	faceted As Boolean,
	force As Boolean,
	angleThreshold As Double
) As Mesh
```


#### Parameters
&nbsp;<dl><dt>softeningRadius</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The softening radius.</dd><dt>chamfer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Specifies whether to chamfer the edges.</dd><dt>faceted</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Specifies whether the edges are faceted.</dd><dt>force</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Specifies whether to soften edges despite too large a radius.</dd><dt>angleThreshold</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Threshold angle (in degrees) which controls whether an edge is softened or not. The angle refers to the angles between the adjacent faces of an edge.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Mesh">Mesh</a><br />A new mesh with soft edges.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>If displacement failed because of an error. The exception message specifies the error.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />