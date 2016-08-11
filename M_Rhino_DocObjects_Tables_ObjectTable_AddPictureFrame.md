# ObjectTable.AddPictureFrame Method 
 

Creates a PictureFrame object from a plane and a path to an image file, Note, a PictureFrame object is just a Plane surface or mesh that has a material with a texture assigned to it that displays in all display modes.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid AddPictureFrame(
	Plane plane,
	string texturePath,
	bool asMesh,
	double width,
	double height,
	bool selfIllumination,
	bool embedBitmap
)
```

**VB**<br />
``` VB
Public Function AddPictureFrame ( 
	plane As Plane,
	texturePath As String,
	asMesh As Boolean,
	width As Double,
	height As Double,
	selfIllumination As Boolean,
	embedBitmap As Boolean
) As Guid
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Plane in which the PictureFrame will be created. Bottom left corner of picture will be at plane's origin, width will be in the plane's x axis direction, height will be in the plane's y axis direction.</dd><dt>texturePath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />path to an image file</dd><dt>asMesh</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the function will make a MeshObject rather than a surface</dd><dt>width</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Width of the resulting PictureFrame. If 0.0, the width of the pictureframe is the width of the image if height is also 0.0 or calculated from the height and aspect ratio of the image if height is not 0.0.</dd><dt>height</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Height of the resulting PictureFrame. If 0.0, the height of the pictureframe is the height of the image if width is also 0.0 or calculated from the width and aspect ratio of the image if width is not 0.0.</dd><dt>selfIllumination</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the image mapped to the picture frame plane always displays at full intensity and is not affected by light or shadow.</dd><dt>embedBitmap</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the funtion adds the the image to the bitmaptable of the document to which the PictureFrame will be added</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />A unique identifier for the object

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />