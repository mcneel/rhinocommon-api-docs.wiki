# ObjRef.GeometryComponentIndex Property 
 

Gets the component index of the referenced (sub) geometry. Some objects have subobjects that are valid pieces of geometry. For example, breps have edges and faces that are valid curves and surfaces. Each subobject has a component index that is > 0. The parent geometry has a component index = -1.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public ComponentIndex GeometryComponentIndex { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property GeometryComponentIndex As ComponentIndex
	Get
```


#### Property Value
Type: <a href="T_Rhino_Geometry_ComponentIndex">ComponentIndex</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ObjRef">ObjRef Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />