# BrepRegion.BoundaryBrep Method 
 

Gets the boundary of a region as a brep object. If the region is finite, the boundary will be a closed manifold brep. The boundary may have more than one connected component.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Brep BoundaryBrep()
```

**VB**<br />
``` VB
Public Function BoundaryBrep As Brep
```


#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />A brep or null on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BrepRegion">BrepRegion Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />