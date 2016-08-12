# BrepFaceList.SplitKinkyFaces Method 
 

Splits any faces with creases into G1 pieces.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool SplitKinkyFaces()
```

**VB**<br />
``` VB
Public Function SplitKinkyFaces As Boolean
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Remarks
If you need to detect whether splitting occured, compare the before and after values of Faces.Count

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_BrepFaceList">BrepFaceList Class</a><br /><a href="Overload_Rhino_Geometry_Collections_BrepFaceList_SplitKinkyFaces">SplitKinkyFaces Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />