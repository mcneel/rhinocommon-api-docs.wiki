# Mesh.Flip Method 
 

Reverses the direction of the mesh.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void Flip(
	bool vertexNormals,
	bool faceNormals,
	bool faceOrientation
)
```

**VB**<br />
``` VB
Public Sub Flip ( 
	vertexNormals As Boolean,
	faceNormals As Boolean,
	faceOrientation As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>vertexNormals</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, vertex normals will be reversed.</dd><dt>faceNormals</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, face normals will be reversed.</dd><dt>faceOrientation</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, face orientations will be reversed.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />