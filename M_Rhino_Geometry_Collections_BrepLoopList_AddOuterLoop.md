# BrepLoopList.AddOuterLoop Method 
 

Create a new outer boundary loop that runs along the sides of the face's surface. All the necessary trims, edges, and vertices are created and added to the brep.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public BrepLoop AddOuterLoop(
	int faceIndex
)
```

**VB**<br />
``` VB
Public Function AddOuterLoop ( 
	faceIndex As Integer
) As BrepLoop
```


#### Parameters
&nbsp;<dl><dt>faceIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />index of face that needs an outer boundary that runs along the sides of its surface.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_BrepLoop">BrepLoop</a><br />New outer boundary loop that is complete.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_BrepLoopList">BrepLoopList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />