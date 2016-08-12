# MeshClash.Search Method (Mesh, Mesh, Double, Int32)
 

Searches the locations where the distance from <i>the first mesh</i> to <i>the second mesh</i> is less than the provided value.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static MeshClash[] Search(
	Mesh meshA,
	Mesh meshB,
	double distance,
	int maxEventCount
)
```

**VB**<br />
``` VB
Public Shared Function Search ( 
	meshA As Mesh,
	meshB As Mesh,
	distance As Double,
	maxEventCount As Integer
) As MeshClash()
```


#### Parameters
&nbsp;<dl><dt>meshA</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />The first mesh.</dd><dt>meshB</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />The second mesh.</dd><dt>distance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The largest distance at which there is a clash. All values smaller than this cause a clash as well.</dd><dt>maxEventCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The maximum number of clash objects.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Intersect_MeshClash">MeshClash</a>[]<br />An array of clash objects.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_MeshClash">MeshClash Class</a><br /><a href="Overload_Rhino_Geometry_Intersect_MeshClash_Search">Search Overload</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />