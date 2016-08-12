# Mesh.GetCachedTextureCoordinates Method 
 

Call this method to get cached texture coordinates for a texture mapping with the specified Id.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public CachedTextureCoordinates GetCachedTextureCoordinates(
	Guid textureMappingId
)
```

**VB**<br />
``` VB
Public Function GetCachedTextureCoordinates ( 
	textureMappingId As Guid
) As CachedTextureCoordinates
```


#### Parameters
&nbsp;<dl><dt>textureMappingId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Texture mapping Id</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Render_CachedTextureCoordinates">CachedTextureCoordinates</a><br />Object which allows access to coordinates and other props.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />