# BrepFace.DuplicateFace Method 
 

Duplicate a face from the brep to create new single face brep.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Brep DuplicateFace(
	bool duplicateMeshes
)
```

**VB**<br />
``` VB
Public Function DuplicateFace ( 
	duplicateMeshes As Boolean
) As Brep
```


#### Parameters
&nbsp;<dl><dt>duplicateMeshes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, shading meshes will be copied as well.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />A new single-face brep synonymous with the current Face.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BrepFace">BrepFace Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />