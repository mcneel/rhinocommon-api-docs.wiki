# BrepLoopList.Add Method (BrepLoopType, BrepFace)
 

Create a new boundary loop on a face. After you get this BrepLoop, you still need to create the vertices, edges, and trims that define the loop.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public BrepLoop Add(
	BrepLoopType loopType,
	BrepFace face
)
```

**VB**<br />
``` VB
Public Function Add ( 
	loopType As BrepLoopType,
	face As BrepFace
) As BrepLoop
```


#### Parameters
&nbsp;<dl><dt>loopType</dt><dd>Type: <a href="T_Rhino_Geometry_BrepLoopType">Rhino.Geometry.BrepLoopType</a><br />\[Missing <param name="loopType"/> documentation for "M:Rhino.Geometry.Collections.BrepLoopList.Add(Rhino.Geometry.BrepLoopType,Rhino.Geometry.BrepFace)"\]</dd><dt>face</dt><dd>Type: <a href="T_Rhino_Geometry_BrepFace">Rhino.Geometry.BrepFace</a><br />\[Missing <param name="face"/> documentation for "M:Rhino.Geometry.Collections.BrepLoopList.Add(Rhino.Geometry.BrepLoopType,Rhino.Geometry.BrepFace)"\]</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_BrepLoop">BrepLoop</a><br />New loop that needs to be filled in

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_BrepLoopList">BrepLoopList Class</a><br /><a href="Overload_Rhino_Geometry_Collections_BrepLoopList_Add">Add Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />