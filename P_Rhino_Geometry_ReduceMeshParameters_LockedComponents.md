# ReduceMeshParameters.LockedComponents Property 
 

List of topological mesh vertices and mesh vertices that will not be moved or deleted in reduction process. Each mesh vertex will lock the corresponding topological mesh vertex. In other words it is not possible to have a locked and non-locked mesh vertex at the same location.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public ComponentIndex[] LockedComponents { get; set; }
```

**VB**<br />
``` VB
Public Property LockedComponents As ComponentIndex()
	Get
	Set
```


#### Property Value
Type: <a href="T_Rhino_Geometry_ComponentIndex">ComponentIndex</a>[]

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_ReduceMeshParameters">ReduceMeshParameters Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />