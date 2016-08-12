# BrepTrimList.AddCurveOnFace Method 
 

Add a new curve on face to the brep

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public BrepTrim AddCurveOnFace(
	BrepFace face,
	BrepEdge edge,
	bool rev3d,
	int curve2dIndex
)
```

**VB**<br />
``` VB
Public Function AddCurveOnFace ( 
	face As BrepFace,
	edge As BrepEdge,
	rev3d As Boolean,
	curve2dIndex As Integer
) As BrepTrim
```


#### Parameters
&nbsp;<dl><dt>face</dt><dd>Type: <a href="T_Rhino_Geometry_BrepFace">Rhino.Geometry.BrepFace</a><br />face that curve lies on</dd><dt>edge</dt><dd>Type: <a href="T_Rhino_Geometry_BrepEdge">Rhino.Geometry.BrepEdge</a><br />3d edge associated with this curve on surface</dd><dt>rev3d</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the 3d edge and the 2d parameter space curve have opposite directions.</dd><dt>curve2dIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />index of 2d curve in face's parameter space</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_BrepTrim">BrepTrim</a><br />new trim that represents the curve on surface

## Remarks
You should set the trim's tolerance and iso values.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_BrepTrimList">BrepTrimList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />