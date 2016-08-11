# BrepFaceList.Flip Method 
 

Flips the orientation of faces.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void Flip(
	bool onlyReversedFaces
)
```

**VB**<br />
``` VB
Public Sub Flip ( 
	onlyReversedFaces As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>onlyReversedFaces</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, clears all BrepFace.OrientationIsReversed flags by calling BrepFace.Transpose() on each face with a true OrientationIsReversed setting. If false, all of the faces are flipped regardless of their orientation.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_BrepFaceList">BrepFaceList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />