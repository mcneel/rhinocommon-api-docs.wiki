# MeshClash.Search Method (IEnumerable(Mesh), IEnumerable(Mesh), Double, Int32)
 

Searches for locations where the distance from <i>a mesh in one set</i> of meshes is less than distance to <i>another mesh in a second set</i> of meshes.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static MeshClash[] Search(
	IEnumerable<Mesh> setA,
	IEnumerable<Mesh> setB,
	double distance,
	int maxEventCount
)
```

**VB**<br />
``` VB
Public Shared Function Search ( 
	setA As IEnumerable(Of Mesh),
	setB As IEnumerable(Of Mesh),
	distance As Double,
	maxEventCount As Integer
) As MeshClash()
```


#### Parameters
&nbsp;<dl><dt>setA</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Mesh">Mesh</a>)<br />The first set of meshes.</dd><dt>setB</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Mesh">Mesh</a>)<br />The second set of meshes.</dd><dt>distance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The largest distance at which there is a clash. All values smaller than this cause a clash as well.</dd><dt>maxEventCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The maximum number of clash objects.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Intersect_MeshClash">MeshClash</a>[]<br />An array of clash objects.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_MeshClash">MeshClash Class</a><br /><a href="Overload_Rhino_Geometry_Intersect_MeshClash_Search">Search Overload</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />