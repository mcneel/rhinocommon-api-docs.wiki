# Mesh.SetTextureCoordinates Method 
 

Set texture coordinates using given mapping and applying given transform. Set lazy to false to generate texture coordinates right away.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void SetTextureCoordinates(
	TextureMapping tm,
	Transform xf,
	bool lazy
)
```

**VB**<br />
``` VB
Public Sub SetTextureCoordinates ( 
	tm As TextureMapping,
	xf As Transform,
	lazy As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>tm</dt><dd>Type: <a href="T_Rhino_Render_TextureMapping">Rhino.Render.TextureMapping</a><br />Texture mapping</dd><dt>xf</dt><dd>Type: <a href="T_Rhino_Geometry_Transform">Rhino.Geometry.Transform</a><br />Transform to apply to the texture mapping</dd><dt>lazy</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Whether to generate lazily (true) or right away (false)</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />