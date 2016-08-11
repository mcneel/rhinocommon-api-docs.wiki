# DisplayBitmap.SetBlendFunction Method 
 

Sets blending function used to determine how this bitmap is blended with the current framebuffer color. The default setting is SourceAlpha for source and OneMinusSourceAlpha for destination. See OpenGL's glBlendFunc for details. 
http://www.opengl.org/sdk/docs/man/xhtml/glBlendFunc.xml


**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void SetBlendFunction(
	BlendMode source,
	BlendMode destination
)
```

**VB**<br />
``` VB
Public Sub SetBlendFunction ( 
	source As BlendMode,
	destination As BlendMode
)
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_Rhino_Display_BlendMode">Rhino.Display.BlendMode</a><br />The source blend mode.</dd><dt>destination</dt><dd>Type: <a href="T_Rhino_Display_BlendMode">Rhino.Display.BlendMode</a><br />The destination blend mode.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayBitmap">DisplayBitmap Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />