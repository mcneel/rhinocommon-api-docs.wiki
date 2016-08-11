# MorphControl.PreserveStructure Property 
 

true if the morph should be done in a way that preserves the structure of the geometry. In particular, for NURBS objects, true eans that only the control points are moved. The PreserveStructure value does not affect the way meshes and points are morphed. The default is false.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool PreserveStructure { get; set; }
```

**VB**<br />
``` VB
Public Property PreserveStructure As Boolean
	Get
	Set
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_MorphControl">MorphControl Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />