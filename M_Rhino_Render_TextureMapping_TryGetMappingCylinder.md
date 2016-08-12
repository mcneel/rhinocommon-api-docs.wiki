# TextureMapping.TryGetMappingCylinder Method 
 

Get a cylindrical projection parameters from this texture mapping.

**Namespace:**&nbsp;<a href="N_Rhino_Render">Rhino.Render</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool TryGetMappingCylinder(
	out Cylinder cylinder
)
```

**VB**<br />
``` VB
Public Function TryGetMappingCylinder ( 
	<OutAttribute> ByRef cylinder As Cylinder
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>cylinder</dt><dd>Type: <a href="T_Rhino_Geometry_Cylinder">Rhino.Geometry.Cylinder</a><br />\[Missing <param name="cylinder"/> documentation for "M:Rhino.Render.TextureMapping.TryGetMappingCylinder(Rhino.Geometry.Cylinder@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />Returns true if a valid cylinder is returned.

## Remarks
Generally, GetMappingCylinder will not return the same parameters passed to SetCylinderMapping. However, the location of the cylinder will be the same. If this mapping is not cylindrical, the cylinder will approximate the actual mapping primitive.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Render_TextureMapping">TextureMapping Class</a><br /><a href="N_Rhino_Render">Rhino.Render Namespace</a><br />