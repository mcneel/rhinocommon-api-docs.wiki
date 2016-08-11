# ViewportInfo.GetSphereDepth Method 
 

Gets near and far clipping distances of a bounding sphere.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool GetSphereDepth(
	Sphere sphere,
	out double nearDistance,
	out double farDistance
)
```

**VB**<br />
``` VB
Public Function GetSphereDepth ( 
	sphere As Sphere,
	<OutAttribute> ByRef nearDistance As Double,
	<OutAttribute> ByRef farDistance As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>sphere</dt><dd>Type: <a href="T_Rhino_Geometry_Sphere">Rhino.Geometry.Sphere</a><br />The sphere to sample.</dd><dt>nearDistance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Near distance of the sphere (can be < 0)</dd><dt>farDistance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Far distance of the sphere (can be equal to near_dist)</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the sphere intersects the view frustum and near_dist/far_dist were set. false if the sphere does not intesect the view frustum.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ViewportInfo">ViewportInfo Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />