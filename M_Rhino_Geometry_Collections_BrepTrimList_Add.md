# BrepTrimList.Add Method (BrepEdge, Boolean, BrepLoop, Int32)
 

Add a new trim that will be part of an inner, outer, or slit loop to the brep.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public BrepTrim Add(
	BrepEdge edge,
	bool rev3d,
	BrepLoop loop,
	int curve2dIndex
)
```

**VB**<br />
``` VB
Public Function Add ( 
	edge As BrepEdge,
	rev3d As Boolean,
	loop As BrepLoop,
	curve2dIndex As Integer
) As BrepTrim
```


#### Parameters
&nbsp;<dl><dt>edge</dt><dd>Type: <a href="T_Rhino_Geometry_BrepEdge">Rhino.Geometry.BrepEdge</a><br />3d edge associated with this trim</dd><dt>rev3d</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the edge and trim have opposite directions</dd><dt>loop</dt><dd>Type: <a href="T_Rhino_Geometry_BrepLoop">Rhino.Geometry.BrepLoop</a><br />trim is appended to this loop</dd><dt>curve2dIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />index of 2d trimming curve</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_BrepTrim">BrepTrim</a><br />new trim

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_BrepTrimList">BrepTrimList Class</a><br /><a href="Overload_Rhino_Geometry_Collections_BrepTrimList_Add">Add Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />