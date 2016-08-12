# TextureMappingType Enumeration
 

Defines enumerated constants for mapping types such as planar, cylindrical or spherical.

**Namespace:**&nbsp;<a href="N_Rhino_Render">Rhino.Render</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum TextureMappingType
```

**VB**<br />
``` VB
Public Enumeration TextureMappingType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Render.TextureMappingType.None">**None**</td><td>0</td><td>No mapping is selected.</td></tr><tr><td /><td target="F:Rhino.Render.TextureMappingType.SurfaceParameters">**SurfaceParameters**</td><td>1</td><td>(u, v) = linear transform of surface params, w = 0.</td></tr><tr><td /><td target="F:Rhino.Render.TextureMappingType.PlaneMapping">**PlaneMapping**</td><td>2</td><td>(u, v, w) = 3d coordinates wrt frame.</td></tr><tr><td /><td target="F:Rhino.Render.TextureMappingType.CylinderMapping">**CylinderMapping**</td><td>3</td><td>(u, v, w) = longitude, height, radius.</td></tr><tr><td /><td target="F:Rhino.Render.TextureMappingType.SphereMapping">**SphereMapping**</td><td>4</td><td>(u, v, w) = longitude,latitude,radius.</td></tr><tr><td /><td target="F:Rhino.Render.TextureMappingType.BoxMapping">**BoxMapping**</td><td>5</td><td>Box mapping type.</td></tr><tr><td /><td target="F:Rhino.Render.TextureMappingType.MeshMappingPrimitive">**MeshMappingPrimitive**</td><td>6</td><td>Mapping primitive is a mesh.</td></tr><tr><td /><td target="F:Rhino.Render.TextureMappingType.SurfaceMappingPrimitive">**SurfaceMappingPrimitive**</td><td>7</td><td>Mapping primitive is a surface.</td></tr><tr><td /><td target="F:Rhino.Render.TextureMappingType.BrepMappingPrimitive">**BrepMappingPrimitive**</td><td>8</td><td>Mapping primitive is a brep.</td></tr></table>

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Render">Rhino.Render Namespace</a><br />