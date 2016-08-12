# BrepFace.ChangeSurface Method 
 

Expert user tool that replaces the 3d surface geometry use by the face.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool ChangeSurface(
	int surfaceIndex
)
```

**VB**<br />
``` VB
Public Function ChangeSurface ( 
	surfaceIndex As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>surfaceIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />brep surface index of new surface.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful.

## Remarks
If the face had a surface and new surface has a different shape, then you probably want to call something like RebuildEdges() to move the 3d edge curves so they will lie on the new surface. This doesn't delete the old surface; call Brep.CullUnusedSurfaces() or Brep.Compact() to remove unused surfaces.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BrepFace">BrepFace Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />