# GeometryBase.ComponentIndex Method 
 

If this piece of geometry is a component in something larger, like a BrepEdge in a Brep, then this function returns the component index.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public ComponentIndex ComponentIndex()
```

**VB**<br />
``` VB
Public Function ComponentIndex As ComponentIndex
```


#### Return Value
Type: <a href="T_Rhino_Geometry_ComponentIndex">ComponentIndex</a><br />This object's component index. If this object is not a sub-piece of a larger geometric entity, then the returned index has m_type = ComponentIndex.InvalidType and m_index = -1.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_GeometryBase">GeometryBase Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />