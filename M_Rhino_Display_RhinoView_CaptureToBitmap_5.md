# RhinoView.CaptureToBitmap Method (Size, DisplayModeDescription)
 

Capture View contents to a bitmap using a display mode description to define how drawing is performed.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Bitmap CaptureToBitmap(
	Size size,
	DisplayModeDescription mode
)
```

**VB**<br />
``` VB
Public Function CaptureToBitmap ( 
	size As Size,
	mode As DisplayModeDescription
) As Bitmap
```


#### Parameters
&nbsp;<dl><dt>size</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfwt6fe5" target="_blank">System.Drawing.Size</a><br />The width and height of the returned bitmap.</dd><dt>mode</dt><dd>Type: <a href="T_Rhino_Display_DisplayModeDescription">Rhino.Display.DisplayModeDescription</a><br />The display mode.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a><br />A new bitmap.

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoView">RhinoView Class</a><br /><a href="Overload_Rhino_Display_RhinoView_CaptureToBitmap">CaptureToBitmap Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />