# RhinoView.CreateShadedPreviewImage Method 
 

Creates a bitmap preview image of model.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool CreateShadedPreviewImage(
	string imagePath,
	Size size,
	bool ignoreHighlights,
	bool drawConstructionPlane,
	bool useGhostedShading
)
```

**VB**<br />
``` VB
Public Function CreateShadedPreviewImage ( 
	imagePath As String,
	size As Size,
	ignoreHighlights As Boolean,
	drawConstructionPlane As Boolean,
	useGhostedShading As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>imagePath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />[in] The name of the bitmap file to create. The extension of the imagePath controls the format of the bitmap file created (bmp, tga, jpg, pcx, png, tif).</dd><dt>size</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfwt6fe5" target="_blank">System.Drawing.Size</a><br />[in] The width and height of the bitmap in pixels.</dd><dt>ignoreHighlights</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if highlighted elements should be drawn normally.</dd><dt>drawConstructionPlane</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the CPlane should be drawn.</dd><dt>useGhostedShading</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if ghosted shading (partially transparent shading) should be used.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful.

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoView">RhinoView Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />