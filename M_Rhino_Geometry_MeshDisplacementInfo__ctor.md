# MeshDisplacementInfo Constructor 
 

Constructs a displacement information instance with default values. Users of this class should not rely on default values to stay constant across service releases.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public MeshDisplacementInfo(
	RenderTexture texture,
	TextureMapping mapping
)
```

**VB**<br />
``` VB
Public Sub New ( 
	texture As RenderTexture,
	mapping As TextureMapping
)
```


#### Parameters
&nbsp;<dl><dt>texture</dt><dd>Type: RenderTexture<br />\[Missing <param name="texture"/> documentation for "M:Rhino.Geometry.MeshDisplacementInfo.#ctor(Rhino.Render.RenderTexture,Rhino.Render.TextureMapping)"\]</dd><dt>mapping</dt><dd>Type: <a href="T_Rhino_Render_TextureMapping">Rhino.Render.TextureMapping</a><br />\[Missing <param name="mapping"/> documentation for "M:Rhino.Geometry.MeshDisplacementInfo.#ctor(Rhino.Render.RenderTexture,Rhino.Render.TextureMapping)"\]</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>If texture or mapping is null.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_MeshDisplacementInfo">MeshDisplacementInfo Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />