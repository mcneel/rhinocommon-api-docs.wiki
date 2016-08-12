# MeshFace.Repair Method 
 

Attempts to repair this mesh face by taking both face indexes and actual vertex locations into account.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Repair(
	Point3d[] points
)
```

**VB**<br />
``` VB
Public Function Repair ( 
	points As Point3d()
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>points</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a>[]<br />Array of vertices with which to consider when repairing the face.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the face was repaired, false if not.

## Remarks
This function assumes the face is invalid and attempts to repair unconditionally. It is only worthwhile to call Repair on faces where IsValid returns false.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_MeshFace">MeshFace Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />